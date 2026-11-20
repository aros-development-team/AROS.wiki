# SMP locking: what the ARM, AArch64 and RISC-V work broke, and how to correct it

Source state: master b6dcaeeaa2. Read from source and git history; nothing
built or run. Section 1 is the original pc design as found in the code
before August 2026; section 4 restores it.

## 1. Expected behaviour (the pc design, 2017)

R1. KrnSpinLock() is exclusion between CPUs only. It does not stop task
    switching or mask interrupts. Callers add Forbid() or Disable()
    (LOCKF_FORBID, LOCKF_DISABLE) when they need that.
R2. A task may hold a lock while it can be switched out. The lock means one
    CPU at a time is in the block, not that the holder keeps its CPU.
R3. Because of R2 the primitive copes with a holder that is not running:
    a write lock taken in task context records its owner; a task-context
    spinner of higher priority drops to the owner's priority and restores
    it afterwards; the fail hook is called while the lock is contended.
    A caller in kernel context records no owner and takes none of that path.
R4. One lock word layout for every port (aros/types/spinlock_s.h): write is
    bit 27, readers are the low 24 bits.
R5. There is no per-task lock. A task belongs to one CPU at a time, and
    its state is changed on that CPU or in kernel context:
    - Wait() takes no spinlock. It runs under Disable(), asks for the switch
      with KrnSwitch(), and the scheduler moves the task ("on smp builds
      switch will move us").
    - Signal() sets the bits with an atomic OR. If the task is running on
      another CPU, or this CPU is not in its affinity mask, the call is
      forwarded to a CPU that owns it by an asynchronous IPI call
      (signal_hook, which runs the full Signal() there). Otherwise it is
      handled locally under Disable() and a waiting task is woken through
      the reschedule system call.
    - SetTaskPri() runs under Disable() and takes the one run list lock for
      the task's state through execlock. SetSignal() and SetExcept() run
      under Disable() alone.
    - The moves between TaskRunning, TaskReady, TaskWait and TaskSpinning
      are made in kernel context, by core_Switch(), core_Dispatch() and the
      reschedule system call, under the run list locks.
R6. Generic rom/exec contains no knowledge of one port's interrupt model.

## 2. What was done wrong

### 2.1 The primitive was not implemented, on any of the three ports

| | arm-native | aarch64-native | riscv-native |
|---|---|---|---|
| Write bit | 0x80000000 (bit 31, the UPDATING position) | bit 27 since 37fdf0893e, bit 31 before | bit 27 |
| Reader count | whole word, 31 bits | low bits | 24 bits |
| Owner | never set | set for every caller, handlers included; never read | task or NULL by trap depth; read only by the watchdog |
| Fail hook | ignored | ignored | ignored, "(void)failhook" |
| Priority handling | none | none | none |
| Private try-lock in the scheduler | core_TrySpinLockWrite | core_TrySpinLockWrite | core_TrySpinLockWrite |

arm-native breaks R4 outright: spinlock.c:36, spintrylock.c:33 and
kernel_scheduler.c:75 use 0x80000000, so SPINLOCK_INIT_WRITE_LOCKED and any
code testing SPINLOCKF_WRITE disagree with the lock functions.

### 2.2 The half of the design that did exist was deleted

Before the series all four ports declared Exec_TaskSpinLockFailHook and three
had EXECTASK_SPINLOCK_LOCK passing it. It was removed from arm-native in
6c8d6bdc38, from aarch64-native in 95f5d15b77 and from riscv-native in
a486ac709a. Each left a near-identical comment; aarch64 and riscv read
"No TS_SPIN machinery here: our KrnSpinLock never calls its failhook, so
spinners just spin. all-pc has the wired-up version." The missing behaviour
was known and written down, not implemented.

### 2.3 The kernel entry was replaced by a function call

krnSysCallReschedTask() is a system call on pc. On the three ports it is
"#define krnSysCallReschedTask(task, state) Exec_ReschedTask((task), (state))"
with the comment "No syscall needed: just list mutation under spinlocks"
(arm-native: "does not need a syscall for reschedule ... no privilege change
required").
krnSysCallSwitch() is likewise a plain call to Exec_SuicideSwitch(). So the
run list moves run in whatever context the caller is in: USR mode on arm,
EL1t on aarch64, task context on riscv. That breaks R5.

On arm-native this is worse than it looks. Exec_ReschedTask() and the list
helpers protect themselves with cpsid, and arch/arm-native/exec/
exec_platform.h:299 admits "In USER mode cpsid is a no-op". The protection
is absent for every task caller and the code depends on a Disable() made
somewhere up the call chain.

### 2.4 Generic exec was rewritten to fit (e53a61c73c, 29e45ae145, 9c1f9604ef)

- A per-task lock, tc_SpinLock, was added to the public struct Task
  (e53a61c73c). The pc design has no such lock (R5); every later change
  below is built on it.

- Wait() takes its own tc_SpinLock, then TaskRunningSpinLock and
  TaskWaitSpinLock, in task context, and carries tc_SpinLock across
  KrnSwitch().
- SetTaskPri(), Signal(), SetExcept(), SetSignal() take tc_SpinLock in task
  context; SetTaskPri() takes a run list lock inside it.
- cpu_Switch() on every port releases "the lock Wait() carried" keyed on
  tc_State == TS_WAIT, not on ownership. Any TS_WAIT task that reaches
  cpu_Switch() is assumed to hold its lock.
- core_Dispatch() already holds the list lock when it needs a task lock, the
  reverse of the order used everywhere else, so each port grew a try-lock
  and a rescan loop.
- rom/exec/exec_intern.h gained EXEC_FIQ_DISABLE and a comment about
  arm-native's dispatcher; rom/exec/signal.c gained
  __AROSEXEC_IPI_RESTRICTED_CTX__ and KERNEL_IPI_CALL_CANCELABLE branches;
  newaddtask.c, remtask.c, service.c, wait.c, setexcept.c and setsignal.c
  gained "Disable() masks the FIQ" reasoning. That breaks R6: the ARM
  interrupt model is now a premise of generic exec.

### 2.5 Result on pc

- #1702: Wait() holding its own tc_SpinLock spins on a run list lock, the
  priority path calls SetTaskPri(me), which takes that tc_SpinLock.
- #1712: Wait() moves the task to TaskWait and core_Switch() moves it again,
  removing the node under TaskRunningSpinLock.
- b86b6bdab4: pc SMP deadlocked at the first task exit until cpu_Switch()
  was patched to drop the carried lock.
- #2141, #2333, #2336: attempts to fix the above by changing the pc
  primitive and the pc scheduler.

## 3. Problems the ARM work was right to raise

These are real and the corrections must keep them solved.

P1. Wait() against a Signal() on another CPU: the signal check, TS_WAIT and
    the move to TaskWait must be one step, or a wake-up is lost.
P2. (tc_State, list membership) must change together, or a waker removes a
    node from a list it is not on.
P3. A task made READY can be run and freed by another CPU at once; the waker
    must not touch it afterwards.
P4. RemTask() and the service task changed the run lists unlocked.
P5. A queued Signal IPI can name a task that has since been freed.
P6. An IPI handler that takes scheduler locks must not interrupt a holder of
    those locks on the same CPU.
P7. The allocator, semaphores, ports and system lists needed locks.

## 4. Corrections

### C1. One KrnSpinLock() body for every port

Move the behaviour into shared code and leave each port only the atomic
steps, so the ports cannot differ again.

- New per-port header kernel_spinlock.h (riscv-native already has the shape)
  providing krnSpinTryWrite(), krnSpinTryRead(), krnSpinReleaseWrite(),
  krnSpinReleaseRead(), krnSpinPause(), all on the spinlock_s.h layout.
- rom/kernel/spinlock.c, spintrylock.c, spinunlock.c become the real
  functions on SMP builds, with the pc behaviour: owner set to the task when
  !KrnIsSuper() and NULL otherwise; fail hook called while contended; the
  priority drop and restore for a task-context spinner on a write lock.
  arch/all-pc/kernel/spin*.c and the three ports' copies are removed.
- Fix the one defect in the pc code while moving it: old_pri is overwritten
  on each pass (arch/all-pc/kernel/spinlock.c:68); save it once.
- Read path uses one compare and exchange on every port, which removes
  SPINLOCKF_UPDATING from use (it stays reserved and is treated as busy).
- arm-native: change the write constant to SPINLOCKF_WRITE and mask the
  reader count to 24 bits.
- Delete the three core_TrySpinLockWrite() copies; use KrnSpinTryLock().
- rom/kernel/spinlock.c autodoc: describe one behaviour.

KrnIsSuper() already gives the right answer for "kernel context" on each
port (ring on pc, mode on arm, SPSel on aarch64, trap depth on riscv), so
the shared body needs nothing else from the port.

### C2. Put the fail hook back

Restore Exec_TaskSpinLockFailHook and its init on arm-native,
aarch64-native and riscv-native (the code deleted by 6c8d6bdc38,
95f5d15b77 and a486ac709a), with the TS_SPIN and TaskSpinning handling in
each scheduler that pc has. With C1 the hook is called on every port. Which
exec locks pass the hook is unchanged from pc today (none); the point is
that the mechanism exists and behaves the same everywhere.

### C3. Restore the original task model in exec and the schedulers

Put rom/exec back on R5 for every port and close the holes in it without a
task lock.

Restored as they were before 9c1f9604ef:
- Wait(): no spinlock, Disable(), KrnSwitch(); the scheduler does the move.
- Signal(): atomic OR; forwarded by IPI to an owning CPU when the task runs
  elsewhere or this CPU is outside its affinity; local wake through
  krnSysCallReschedTask() otherwise. signal_hook runs the full Signal().
- SetTaskPri(): Disable() and the one run list lock through execlock.
- SetSignal(), SetExcept(): no spinlock.
- krnSysCallReschedTask() and krnSysCallSwitch() are kernel entries on arm,
  aarch64 and riscv, as on pc: add SC_RESCHEDTASK to
  rom/kernel/kernel_syscall.h, handled in core_SysCall() by the port's
  Exec_ReschedTask(). A caller already in kernel context (KrnIsSuper(), the
  IPI hook for instance) calls it directly, as pc's handler is reached from
  supervisor today.
- tc_SpinLock is taken nowhere: not in exec, not in Exec_ReschedTask() or
  X86_HandleReschedTask(), not in any scheduler. The carried lock, its
  release in every cpu_Switch(), and the try-lock and rescan loops in every
  core_Dispatch() all go.
- tc_SpinLock is removed from struct Task (compiler/include/exec/tasks.h),
  together with the tc_Pad that stands in for it on non-SMP exec builds.
  It is the last member, added by e53a61c73c inside
  "#if defined(__AROSPLATFORM_SMP__)", so removing it restores the layout
  from before August 2026. struct Process begins with a struct Task, so
  every Process field moves back by sizeof(spinlock_t) on SMP platforms:
  this is an ABI change and needs a full rebuild of everything, contrib and
  ports included, from a fresh target tree. The remaining references go
  with it: rom/exec/exec_util.c, rom/exec/semaphores.c,
  rom/exec/newaddtask.c, rom/task/SetTaskAffinity.c, the generated Rust
  bindings in tools/crosstools/rust/crates/aros-mui-sys and the
  wpa_supplicant mmakefile. The Library, MemHeader and SoftInt locks added
  by the same commit are in use and stay.
- Two users of tc_SpinLock protect something real, the task's affinity
  mask: Exec_InitETask() copying the parent's mask (rom/exec/exec_util.c:154)
  and SetTaskAffinity() rewriting it (rom/task/SetTaskAffinity.c:112). Both
  move to iet_TaskLock, the internal ETask lock that has existed since 2015
  for "modifying certain internal task fields" and already guards the rest
  of the IntETask. iet_CpuAffinity is an IntETask field, so that is where
  it belonged in the first place.

Corrections inside that model, for the problems in section 3:
- P2, two wakers and stale state. One rule: tc_State and list membership
  change together, in kernel context, while holding the lock of the list
  the task is on. The reschedule handler picks the lock from tc_State, takes
  it, and re-reads tc_State; if it changed, it drops the lock and starts
  again, or returns if the task is no longer waiting. X86_SetTaskState()
  writes the state inside the lock (it wrote it before taking the lock in
  2017, which is the original hole).
- P1 and P2, Wait(). The original Wait() wrote TS_WAIT before the switch,
  so for a moment the task was TS_WAIT and still on TaskRunning, and a
  signaller on another CPU could take the local path and remove it from the
  wrong list. Correction: Wait() leaves tc_State at TS_RUN and passes the
  park request to the switch in a per-CPU scheduler flag (one more TLSSF_
  bit beside Quantum, Switch and Dispatch); core_Switch() sets TS_WAIT as it
  moves the task to TaskWait. Until then every other CPU sees a task running
  on its own CPU and forwards the signal there by IPI, which is exactly what
  R5 intends. The IPI is taken after the switch, finds the task parked, and
  wakes it; if it arrives before Wait() has disabled, Wait() sees the bit.
  No wake-up is lost and no re-check is needed.
- P3. Signal() and SetTaskPri() read the priority and affinity they need
  before the reschedule call and do not read the task after it.
- P4. EXEC_REMTASK_NEEDSSWITCH stays; RemTask() and the service task go
  through the kernel entries, under the list locks.
- P5. Keep the cancelable call API so RemTask() can drop queued signal calls
  naming the task, and provide it on pc (the pc IPI pool already has what it
  needs; this is the useful part of #2141 commit 4). It is internal to
  kernel_ipi.c and does not change how signals are delivered.

### C4. Take the ARM interrupt model out of generic exec

- Remove EXEC_FIQ_DISABLE/RESTORE and the list helpers that use them from
  rom/exec/exec_intern.h. After C3 the run list locks are written only in
  kernel context, where the ARM ports can mask FIQ for real in their own
  code (EXEC_IRQFIQ_DISABLE). P6 is then solved inside arch/arm-native and
  arch/aarch64-native, where it belongs.
- Remove __AROSEXEC_IPI_RESTRICTED_CTX__. signal_hook calls Signal() on every
  port, as on pc. The ARM ports must make their IPI context able to run it:
  Disable(), Enable() and the reschedule entry must not trap when already in
  kernel context. That is arch work, not a second Signal() in rom/exec.
- Disable() masks every maskable interrupt on the CPU, the IPI included, as
  cli does on pc. On ARM that means it keeps masking FIQ. This is the only
  place the FIQ needs to appear, and it is in arch code already.
- Remove the "Disable() masks the FIQ" comments and the Disable() pairs
  added only for that reason in newaddtask.c, remtask.c and service.c.

### C5. Review the other locks from the series against R1 to R3

50d9a4a3cc, 5452ee32f5 and da12ddd7b0 are sound in what they protect (P7)
but were written for a primitive without R3. With C1 they get the pc
behaviour on every port. Two things to fix:

- task.resource takes TaskListSpinLock with no Forbid() on SMP
  (rom/task/task_execfuncs.c:139, task_support.c:24, :59) and calls
  FreeMem() while holding it. Decide per site whether it should be
  LOCKF_FORBID.
- memory.c states "Interrupt users must exclude task access themselves",
  and pciusb calls AllocVec()/FreeVec() from its soft interrupt
  (rom/usb/pciusb/buffer.c). That is a driver fix, separate from this.

### C6. pc cleanup

- Revert the cpu_Switch() unlock from b86b6bdab4; nothing carries a lock.
- X86_HandleReschedTask(): replace the tc_SpinLock taken since 467f8fe329
  with the lock-then-recheck rule of C3.
- core_Switch(): it is again the only code that moves a waiting task, so
  the double move at kernel_scheduler.c:211 and :284 becomes the single
  intended one; it sets TS_WAIT under TaskWaitSpinLock.
- Close #2333 and #2336; #2141 commits 3 and 6 are superseded. #2141
  commit 4's cancel API is wanted (P5), reworked for the restored Signal().

## 5. Order of work

1. C1 with C2. Self-contained, no behaviour change on pc apart from the
   old_pri fix and the read path. Build all four ports.
2. C3 in rom/exec with C6 on pc, since pc is the reference and its kernel
   side is nearly the original code.
3. C3 kernel side on aarch64-native, then arm-native, then riscv-native
   (riscv is a port of the aarch64 code, so it follows mechanically).
4. C4, which is mostly deletions once step 3 is done.
5. C5.

Each step: full build, then test/smp (Sched, Lists, SigRace, Preempt, Proc,
Affinity, DoIO, Timer, Sem) on pc at 4 and 16 CPUs, and a boot on the SMP
targets available.

## 6. Decisions, settled by the original design

- Wait() uses KrnSwitch() as it always did. No new system call. The only
  addition is the per-CPU park flag in C3.
- Cross-CPU Signal() is forwarded by IPI to a CPU that owns the task. That
  forwarding is how the design arbitrates a task between CPUs, so it stays.
- There is no per-task lock.
- Disable() masks the IPI on every port.

- tc_SpinLock is removed from struct Task, restoring the layout from before
  the ARM series.
