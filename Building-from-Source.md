# Building from Source

C64UX is written entirely in 6502 assembly and assembled using the **ACME** cross-assembler. This page covers how to build the project from source on your development machine.

---

## Prerequisites

### ACME Cross-Assembler

ACME is a free, open-source cross-assembler for 6502 and related processors. It runs on Linux, macOS, and Windows.

- **Source and binaries:** [ACME on SourceForge](https://sourceforge.net/projects/acme-crossass/)
- **GitHub mirror:** [ACME on GitHub](https://github.com/meonwax/acme)

Install ACME so that it is available in your system PATH, or reference it by its full path when assembling.

---

## Source Files

The main source file is:

```
c64ux.asm
```

This single file contains all subsystems: boot, console, filesystem, editor, authentication, time, disk I/O, REU, and theming. The project uses no external includes or linked libraries beyond standard KERNAL entry points.

---

## Assembling

Run ACME with the Commodore binary output format:

```sh
acme -f cbm -o c64ux.prg c64ux.asm
```

| Flag | Purpose |
|------|---------|
| `-f cbm` | Output in Commodore PRG format (includes a two-byte load address header) |
| `-o c64ux.prg` | Output filename |
| `c64ux.asm` | Input source file |

A successful build produces `c64ux.prg` with no errors or warnings.

---

## Running the Binary

### In an Emulator (VICE)

1. Open VICE (x64 or x64sc)
2. Go to **File → Smart attach disk/tape/cartridge...** or drag the `.prg` file onto the VICE window
3. Type `RUN` at the BASIC prompt if the program does not auto-start

To test with REU support in VICE, enable REU emulation under **Settings → Cartridge/IO settings → REU** and select an appropriate size (256KB or 512KB is sufficient).

To test with disk drives, attach a `.d64` disk image to device 8 (or additional devices 9–11) through the VICE drive settings.

### On Real Hardware

Transfer `c64ux.prg` to a disk image or SD card compatible with your setup:

- **SD2IEC** — Copy the `.prg` to the SD card and load with `LOAD "C64UX",8,1` then `RUN`
- **Ultimate 64 / Ultimate-II+** — Place the file on the USB drive or use the network transfer feature
- **1541 Ultimate** — Mount a `.d64` image containing the file
- **Physical 1541 drive** — Write the `.prg` to a 5.25" floppy using a tool like [OpenCBM](https://spiro.trikaliotis.net/opencbm) and a compatible cable

Once loaded, type `RUN` to launch C64UX.

---

## Build Verification

After assembling, verify the output:

1. **File size** — The `.prg` file is about 16 KB as of v0.9. The build fails with `C64UX code/data overlaps FS_HEAP_BASE heap area` if the program would grow into the heap at `$6000`
2. **Load address** — The first two bytes of the `.prg` are the load address in little-endian format; for a standard BASIC-area program this is typically `$0801`
3. **Test run** — Launch in VICE and confirm the boot sequence completes and the login prompt appears

---

## Pre-Built Binaries

If you prefer not to build from source, versioned `.prg` binaries are available on the [Releases](https://github.com/ascarola/c64ux/releases) page.

---

## Related Pages

- [Boot Sequence and Login](Boot-Sequence-and-Login) — What to expect when the program starts
- [Commands](Commands) — Full command reference
- [Version History](Version-History) — Changes across releases