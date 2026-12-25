# Redox ARMv7 toolchain porting notes

This document records the Rust toolchain work required for Redox's ARMv7-A /
AArch32 bring-up, initially targeting the Allwinner H3 and Cortex-A7 in the
Orange Pi One.

## Existing ARM support and Redox gap

This tree already contains Rust target specifications for several ARMv7
operating-system and bare-metal targets. The target-specification tree inspected
for this branch does not contain an ARMv7 Redox target specification. Existing
ARMv7 backend support therefore must not be confused with a working
`armv7-unknown-redox` target.

## Porting and validation checklist

- Define and review the Redox ARMv7 target specification, including AAPCS32,
  endianness, float ABI, linker flavor, relocation model, and target features.
- Ensure `core`, `alloc`, `compiler_builtins`, and the required `std`
  components can be built for the selected target.
- Verify the LLVM backend and code-generation options used for Cortex-A7.
- Build the compiler and standard library from the Redox toolchain's supported
  host environment, then compile representative Redox userspace crates.
- Validate linking and execution with the Redox ARMv7 sysroot, kernel ABI, and
  runtime rather than relying only on successful cross-compilation.

## Status

**Redox ARMv7 toolchain support is not yet established by this note.** The
target name above is a porting target, not a claim that this branch already
ships a built-in or production-ready target.
