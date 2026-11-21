- **ARM attributes section optional in practice:** a comment says only files
  with an attributes section are allowed, but a file without one skips the
  check and loads.

### Thumb-2 library stub jumps to the vector slot

- **Where:** `arch/arm-all/include/aros/genmodule-thumb2.h` lines 31-35.
- **What:** the stub computes `sub.w r12, r12, #lvo*LIB_VECTSIZE` and then
  does `bx r12`. That branches to the address *of* the vector slot. The
  Thumb-2 `struct JumpVec` (`aros-armel/cpu-thumb2.h` line 102) holds only a
  pointer, so the slot contains an address, not code. The stub also leaves
  `r12` holding the slot address instead of the library base.
- **Effect:** C-style library calls cannot work on Thumb-2 builds.
- **Fix:** load the pointer from the slot and branch to it, keeping the base
  in `r12`, as the ARM-state stub in `genmodule.h` does.