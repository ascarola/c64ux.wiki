# Welcome to the C64UX Wiki

**C64UX** is a Unix-inspired shell written entirely in 6502 assembly for the Commodore 64. It combines a RAM-resident filesystem, a nano-style text editor, Commodore DOS integration, disk bridging, optional REU support, user authentication, and theming into a minimalist yet surprisingly capable retro system environment.

**Current version:** v0.9
**Author:** Anthony Scarola

---

## Quick Start

1. Download the latest `.prg` binary from the [Releases](https://github.com/ascarola/c64ux/releases) page
2. Load and run on real C64 hardware (including Ultimate 64) or an emulator such as VICE
3. On first launch, create your username and password when prompted
4. On subsequent launches, log in with your credentials to enter the shell

No ROM patching is required — C64UX relies exclusively on standard KERNAL routines.

---

## Wiki Pages

### Getting Started
- **[Commands](Commands)** — Full command reference with usage and examples
- **[Boot Sequence & Login](Boot-Sequence-and-Login)** — How the startup process and authentication work
- **[Themes](Themes)** — Changing the system color scheme

### Core Features
- **[RAM Filesystem](RAM-Filesystem)** — How the in-memory filesystem is structured
- **[Nano Editor](Nano-Editor)** — Using the built-in multi-line text editor
- **[Disk Bridging](Disk-Bridging)** — Saving and loading files between RAM and disk (SEQ format)
- **[REU Persistence](REU-Persistence)** — Preserving the filesystem across sessions with a RAM Expansion Unit

### Reference
- **[Building from Source](Building-from-Source)** — Assembling with ACME
- **[Version History](Version-History)** — Changelog across releases
- **[Architecture](Architecture)** — Subsystem design and memory layout

---

## Feature Highlights

### Unix-Style Shell
C64UX provides a command-driven interface reminiscent of early Unix systems. The prompt displays the logged-in username and supports familiar commands like `LS`, `CAT`, `CP`, `MV`, `RM`, `PWD`, `UNAME`, and `WHOAMI`.

### RAM Filesystem
Files are stored in a contiguous heap in RAM with a fixed-size directory table. Each entry tracks the filename (8 characters), start address, length, and creation date/time. Space from deleted or overwritten files is reclaimed automatically (v0.9). The filesystem is volatile by default but can be persisted via REU or disk.

### Built-in Editor
The `NANO` command opens a multi-line text editor inspired by GNU nano. Enter text line by line, and type a single `.` on its own line to save and exit. Lines are stored with CR (`$0D`) separators.

### Disk Integration
Bridge files between the RAM filesystem and Commodore disk drives (devices 8–11) using `SAVE` and `LOAD`. Files are stored in SEQ format. The `DRIVE` command sets the default device, and the `DOS` command sends raw Commodore DOS commands to the active drive.

### REU Support
On systems equipped with a RAM Expansion Unit, `SAVEREU` and `LOADREU` use DMA to snapshot and restore the entire RAM filesystem — directory table and heap — without any disk I/O.

### Login & Themes
v0.7 introduced user authentication with disk-persisted credentials and three color themes (`NORMAL`, `DARK`, `GREEN`) selectable via the `THEME` command. As of v0.8, the selected theme and session date are saved to the CONFIG file and restored automatically on the next launch — no re-entry required.

---

## Command Quick Reference

| Command | Description |
|---------|-------------|
| `HELP` | Show available commands (paged) |
| `LS` | List RAM filesystem files |
| `STAT` | Show detailed file metadata |
| `CAT` | Display file contents |
| `WRITE` | Create or overwrite a RAM text file |
| `NANO` | Edit or create a file (multi-line editor) |
| `RM` | Delete files (supports prefix wildcards) |
| `CP` | Copy a RAM file |
| `MV` | Rename a RAM file |
| `SAVE` | Save RAM file to disk (SEQ) |
| `LOAD` | Load disk file into RAM |
| `DRIVE` | Show or set default disk device (8–11) |
| `SAVEREU` | Save RAM filesystem to REU |
| `LOADREU` | Restore RAM filesystem from REU |
| `WIPEREU` | Clear REU filesystem image |
| `PASSWD` | Change current user password |
| `THEME` | View or change color theme |
| `MEM` | Show RAM filesystem usage |
| `DATE` | Show session date |
| `TIME` | Show session time |
| `UPTIME` | Show system uptime |
| `PWD` | Show working path |
| `UNAME` | Show system/version info |
| `VERSION` | Show version/build info |
| `WHOAMI` | Show current username |
| `CLEAR` | Clear screen |
| `DOS` | Send Commodore DOS command |
| `EXIT` | Return to BASIC |

---

## Requirements

- **Hardware:** Commodore 64 (or compatible — Ultimate 64, C64 Reloaded, etc.)
- **Emulator:** VICE or any cycle-accurate C64 emulator
- **Optional:** 1541/1571/1581 disk drive (or emulated equivalent) for disk bridging
- **Optional:** RAM Expansion Unit (REU) for filesystem persistence

---

## Building from Source

Assemble using [ACME](https://sourceforge.net/projects/acme-crossass/):

```sh
acme -f cbm -o c64ux.prg c64ux.asm
```

---

## License & Links

- **Repository:** [github.com/ascarola/c64ux](https://github.com/ascarola/c64ux)
- **Releases:** [Download binaries](https://github.com/ascarola/c64ux/releases)