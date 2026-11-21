This page list items that are needing addressed with the x86/x86_64 hardware support.


### red zone not disabled on darwin and mingw32

- **Where:** `configure.in`
- **What:** `$(CFLAGS_NO_RED_ZONE)` is added to `x86_64_isa_extra` only in the
  `linux` (lines 1454, 1486) and `pc` (lines 1650, 1671) target cases. The
  `darwin-x86_64` and `mingw32-x86_64` cases use `ISA_X8664_FLAGS` without it.
- **Effect:** AROS code built by those two configurations uses the red zone,
  so it is not built to the same ABI as `pc-x86_64` / `linux-x86_64`.
- **Fix:** add `-mno-red-zone` to the common `ISA_X8664_FLAGS` definition
  (next to `-mcmodel=large`, around line 1392) so every x86_64 target gets it,
  and drop the per-target additions. The additions at 1454 and 1650 sit in the
  i386 branches, where they have no effect on 32-bit code.


- **x86_64 AVX-512:** XCR0 and the `xsave` mask are `0b111` (x87, SSE, AVX).

- **Clang i386 `size_t`:** the GCC patch sets `SIZE_TYPE` to
  `long unsigned int`; no matching override was found in the clang patch,
  which would change C++ name mangling.

pc-i386/kernel
---------------
+ AROS fails to boot on some hardware with missing or broken ACPI support.
+ additional cpu cores sometimes appear to start up at a very low speed (particularly in vm's) resulting in delays when booting and noticeable slowness in code running on those cores.
+ MSI interrupt support needs implemented. Some PCI-e drivers explicitly need MSI interrupts to handle all of the possible events the device generates (particularly gigabit NIC drivers).


nouveau.hidd
------------
+ currently disabled due to needing adapted/updated with newer drm/kms/x code to work with newer gallium code.


pc-x86_64/AHI
-------------
+ Most drivers do not work yet on the 64bit builds. Many will need to use bounce buffers when pushing data to the cards due to 32bit limitations in their hardware.


pc-x86_64/USB
-------------
+ USB is very problematic under 64bit, needs investigated (e.g. crashing when attempting to format USB keys).


nvme.device
-----------
+ NVMe devices need a new driver to interface with. Modern pc hardware use this interface to provide high performance IO.

