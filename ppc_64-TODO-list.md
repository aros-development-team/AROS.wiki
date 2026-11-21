- **PPC `R_PPC_REL24` has no range check** (the ARM and AArch64 branch
  relocations do).

- **PowerPC AltiVec:** `struct ExceptionContext` has room for it, but no
  kernel saves it.

- **`AROS_QUADALIGN` / `AROS_DOUBLEALIGN` do not match the compiler** 
  (`AROS_DOUBLEALIGN` 4 vs 8). These feed `InitStruct()`.
- **PowerPC `long double`:** `compiler/crt/stdc/include/aros/stdc/float.h`
  has no PowerPC branch, so it falls into the 80-bit extended fallback.

### darwin-ppc: no `AROS_HOST_BARRIER`

- **Where:** `arch/ppc-all/include/aros/cpu.h` (no definition);
  `arch/all-darwin/README.txt` lines 36-39.
- **What:** the README states that Darwin calls clobber a register AROS
  expects to be preserved, and that a PowerPC `AROS_HOST_BARRIER` "similar to
  ARM version" is needed. None exists, so the empty default from
  `compiler/include/aros/cpu.h` applies.
- **Effect:** `darwin-ppc` is not a working port.
- **Fix:** identify the register(s) concerned and define `AROS_HOST_BARRIER`
  for PowerPC as a clobber declaration, as `aros-armel/cpu.h` does for `r9`.

### `__AROS_GM_STACKCALL`: r12 saved and restored at different offsets

- **Where:** `arch/ppc-all/include/aros/genmodule.h`
- **What:** line 126 saves the library base with `stw %r12,44(%r1)`; line 139
  restores it with `lwz %r12,40(%r1)`. Slot 40 is never written.
- **Effect:** after the thunk, `r12` holds an undefined value instead of the
  library base when the real function is entered. This affects C-style
  functions of per-opener/per-task base libraries on PowerPC.
- **Fix:** use the same offset in both instructions.
