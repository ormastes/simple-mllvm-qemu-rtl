<p align="center"><img src="https://raw.githubusercontent.com/ormastes/simple/release/1.0.0/assets/brand/simple-iceman.svg" width="72" alt="Simple"></p>

# simple-mllvm-qemu-rtl

A unified compiler backend and CPU emulator written in Simple, built around a shared IR (IR_TC), with RTL co-simulation hooks.

Part of the [Simple](https://github.com/ormastes/simple) ecosystem; see also [simply](https://github.com/ormastes/simply).

## Status

Version 0.1.0 (see `capsule.sdn`). Guest emulators exist for RISC-V (RV32/RV64), x86, AVR and i8086; the host backend targets x86_64.

## Quick start

```sh
simple test test/unit/
simple test test/integration/rv32_emulator_spec.spl
```

## Layout

```
capsule.sdn   # module-capsule manifest (entity / feature / transform dimensions)
src/
  core/       # IR types, builder, printer, verifier
  frontend/   # LLVM reader and MIR bridge
  opt/ transform/  # optimizer passes
  backend/    # x86_64 instruction selection, encoding, register allocation
  guest/      # guest CPU definitions: riscv, x86-family, avr, i8086
  format/     # IR binary/compact/bitcode formats
  rtl/        # RTL simulation bridge and engine
  linker/ runtime/ timing/ trace/ libwidth/
rtl/          # picorv32 stub (Verilog)
tools/        # mock and Verilator runner scripts for RTL simulation
test/         # unit and integration specs
```

## Testing

Specs live in `test/unit` and `test/integration` and run with `simple test`.

## License

No LICENSE file is present in this repository yet.
