Subject: exec SMP locking from the ARM series breaks the pc port

The ARM SMP work ignored how the spinlock primitive is defined to behave and
how SMP exec was built on it, and replaced both in generic code with a
different model. The pc implementation had been in the tree for nine years
and is the reference for that behaviour. It was not followed on ARM, it was
not asked about, and rom/exec was then rewritten to suit the ARM version.
That is the cause of the pc SMP hangs now being chased in #1702, #1712,
#2141, #2333 and #2336, and it has to be put right at the source rather than
patched around on pc.

The commits in question are 29e45ae145 (exec: add per-arch spinlock and
barrier primitives) and above all 9c1f9604ef (exec: arbitrate task state,
signalling and scheduling).

**What the existing behaviour was.**

SMP exec was designed on pc in 2017. The rules it was built on:

KrnSpinLock() gives exclusion between CPUs and nothing else. It does not stop
task switching and does not mask interrupts. A caller that needs either pairs
the lock with Forbid() or Disable() itself, which is what LOCKF_FORBID and
LOCKF_DISABLE in execlock.resource are for.

A task may hold a lock with neither, and may be switched out while holding
it. That is intended. A lock taken by a task means one CPU at a time is in
the protected block, not that the holder keeps its CPU; a lock that pinned
its holder would let any task stop scheduling on a CPU. The consequence is
that a task-held lock is not held for a bounded time, so the primitive has to
cope with a holder that is not running. On pc it does: a write lock taken in
user mode records its owner in s_Owner, and a spinner of higher priority
drops to the owner's priority so the owner gets the CPU
(arch/all-pc/kernel/spinlock.c). The fail hook and TS_SPIN are the other half
of the same design. A caller in supervisor state records no owner and takes
none of that path.

Because of that, exec on pc never took a scheduler lock in user mode. Wait()
set TS_WAIT and called KrnSwitch(), with the comment "on smp builds switch
will move us". The move between TaskRunning, TaskReady and TaskWait was done
by core_Switch() and by the reschedule system call, in supervisor state.
tc_SpinLock existed in struct Task and nothing took it.

**What the ARM ports did instead.**

They do not implement the primitive. They implement a different, weaker one
under the same name.

arch/arm-native/kernel/spinlock.c is still the 2015 placeholder, a bare
ldrex/strex loop written two years before SMP exec existed: no owner, no fail
hook, no priority handling. The 2026 series brought ARM SMP up on top of it
(e90c5a7d98) without adding any of the three. The aarch64 one is worse,
because it was written new in September 2026 (95f5d15b77) with the pc
implementation and the shared spinlock_t, s_Owner included, sitting in the
tree: it stores the owner, with the comment "Without an owner a leaked lock
is just a set bit", and never reads it. The fail hook argument is ignored on
both.

A lock like that is only safe when every holder is short and can never be
switched out. That is not a rule of this system. It is a restriction the ARM
code needs because of what it left out, and the series then imposed it on
everyone by writing generic exec to it.

**What the series changed.**

9c1f9604ef put the ARM assumption into generic exec, for every port:

Wait() takes its own tc_SpinLock in user mode, then TaskRunningSpinLock and
TaskWaitSpinLock through exec_TaskRemoveRunning() and exec_TaskEnqueueWait(),
and carries tc_SpinLock across KrnSwitch() (rom/exec/wait.c:72, :99, :100,
:113). SetTaskPri(), Signal(), SetExcept() and SetSignal() take tc_SpinLock
in user mode in the same way.

On pc every one of those is a task-owned write lock, so every one of them is
now subject to owner tracking and the priority drop, in code that runs inside
Disable() where the holder cannot be switched out and the drop has no
purpose.

**Why that breaks pc.**

1. Wait() deadlocks on itself. Two tasks call Wait() on different CPUs. The
   first holds TaskRunningSpinLock, the second spins on it, sees an owner of
   lower priority and calls SetTaskPri(me). SetTaskPri() takes
   me->tc_SpinLock (rom/exec/settaskpri.c:79), which Wait() already holds.
   The CPU spins with interrupts off. This is #1702.

2. The transition has two owners. Wait() now moves the task to TaskWait
   itself, and core_Switch() still does its own move: it removes the node,
   now on TaskWait, under TaskRunningSpinLock, and enqueues it on TaskWait
   again (arch/all-pc/kernel/kernel_scheduler.c:211, :284). The list is
   edited under the wrong lock. This is the list corruption in #1712.

3. pc SMP did not boot with it. x86_64 cpu_Switch() never released the lock
   Wait() carried across KrnSwitch(), so every waiting task kept its own
   tc_SpinLock and the first Signal() at one spun for good; the build
   deadlocked at the first task exit. That was patched ten days later in
   b86b6bdab4, by releasing the lock before core_Switch(), which is what
   leaves the task open to a wake-up from another CPU while core_Switch() is
   still moving it.

4. The repairs now on the table go the wrong way. #2333 and #2141 remove the
   priority handling from KrnSpinLock(), on the reasoning that a spinlock is
   held for a bounded time. That is the ARM model stated as a pc fact. It
   would leave the task-context holders pc does have, mh_SpinLock through
   Allocate(), Deallocate() and the pools and TaskListSpinLock in
   task.resource, with nothing to stop a higher priority spinner starving
   them.

The pc primitive did not change in any of this, and it is not at fault. Code
written against an incomplete implementation of it was put into generic exec
and applied to the port that implements it properly. A pc SMP build could not
get past its first task exit with that commit in, so it was not booted there
before it was merged.

**What is needed.**

The arbitration itself is wanted: checking the signals, setting TS_WAIT and
joining TaskWait has to be one step against a Signal() on another CPU, and
the old pc code did not guarantee that. Where it is done is the problem.

1. On pc the task state and run list transitions go back to supervisor
   state. X86_HandleReschedTask() already does the wake-up half there under
   the task lock (arch/all-pc/exec/platform_init.c:312). Wait() should enter
   the kernel and have the check, the park and the switch done there. No user
   mode path on pc should hold a tc_SpinLock or a run list lock across
   another acquisition.

2. The ARM and aarch64 primitives are brought up to the defined behaviour:
   owner, priority handling and the fail hook. Until they are, nothing in
   generic rom/exec may depend on a bare spinlock, and whatever those ports
   need in the meantime lives under arch/, not in shared code. An existing
   implementation is the specification; a port that cannot meet it yet says
   so and does not redefine it.

3. The rest of the same series takes locks in exec under Forbid() only:
   50d9a4a3cc (system lists, semaphores, libraries), 5452ee32f5 (allocator)
   and da12ddd7b0 (ETask). Each needs checking against the pc rules above,
   in particular which of those locks a task can hold while it can be
   switched out.

4. Changes to locking in rom/exec need a pc SMP boot and the test/smp suite
   before they go in, not only the port they were written for.
