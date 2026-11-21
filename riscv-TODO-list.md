- **RISC-V `NewStackSwap`** does not align `stk_Pointer` to 16 bytes; the x86_64 version does.

- **RISC-V vector extension:** detected at boot and the context is laid out,
  but save/restore is a TODO (`arch/riscv64-sbi/kernel/kernel_cpu.c`).

- **`AROS_QUADALIGN` / `AROS_DOUBLEALIGN` do not match the compiler** on
  RV32 (4 vs 8). These feed `InitStruct()`.
