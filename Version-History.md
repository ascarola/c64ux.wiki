# Version History

This page documents all released versions of C64UX. Pre-built binaries for each version are available on the [Releases](https://github.com/ascarola/c64ux/releases) page.

---

## v0.7.3 — RESET Command

**Released:** February 27, 2026

### New Features

- **RESET command** — Clears the entire RAM filesystem and reclaims all heap space after a confirmation prompt (`WARNING: ALL RAM FILES WILL BE LOST. TYPE Y TO CONFIRM:`). Provides a way to recover from heap exhaustion caused by repeated edits and deletions without restarting C64UX entirely. Typing anything other than `Y` aborts with no changes.

---

## v0.7.2 — Dead Code Cleanup

**Released:** February 27, 2026

### Internal Improvements

- Removed unreachable dead code in `cmd_mem` — after `print_free_mem_line` was extracted as a reusable subroutine, the original inline implementation (~24 lines) was never removed. The dead block has been deleted; behavior of the `MEM` command is unchanged.

---

## v0.7.1 — Password Obfuscation

**Released:** February 27, 2026

### Security Fix

- **Password obfuscation in CONFIG file** — The password is now XOR-obfuscated (key `$A5`) before being written to the `CONFIG` SEQ file on disk, and deobfuscated on read. Prevents the password from appearing as readable ASCII when the file is inspected from another program. The in-memory representation remains plaintext.

### Upgrade Note

The CONFIG file format changed in this release. Users upgrading from v0.7 must delete their existing `CONFIG` file from disk. C64UX will prompt for a new username and password on first launch.

---

## v0.7 — Themes, Login, and a Proper Boot Sequence

**Released:** February 9, 2026

This release focuses on system identity, usability, and polish, moving C64UX closer to feeling like a self-contained operating environment rather than just a shell.

### New Features

- **User credentials and login system** — Username and password authentication with first-run interactive setup. Credentials are stored on disk in a SEQ config file and loaded automatically on subsequent launches. Three failed login attempts return the user to BASIC.
- **PASSWD command** — Change the current user password at any time.
- **Color themes** — New `THEME` command with three options: `NORMAL`, `DARK`, and `GREEN`. Themes control border, background, and text colors. Reset to `NORMAL` on each program run and re-applied after the banner to avoid PETSCII conflicts.
- **System-style boot sequence** — Staged initialization messages inspired by systemd, displaying kernel start, memory check, filesystem initialization, heap allocation, hardware detection, REU detection, and device mounting. Includes timed delays for a realistic boot feel. Screen clears after boot for a clean banner display.

### Internal Improvements

- Startup flow reorganized into a dedicated `boot_sequence`
- Filesystem initialization moved into the boot process
- REU detection integrated into boot
- Configuration load/save logic for persistent credentials
- Clock initialization and uptime tracking cleaned up
- Improved separation between setup, login, and shell entry

---

## v0.6.1 — Drive Selection, SEQ File Support, and UX Improvements

**Released:** February 3, 2026

This release improves disk handling, usability, and correctness of file I/O with explicit drive selection and proper Commodore SEQ file support.

### New Features

- **DRIVE command** — Set or view the default disk device (8–11).
- **Per-command drive override** — `SAVE` and `LOAD` accept optional drive prefixes (e.g., `SAVE 9:FILE`, `LOAD 10:FILE`). If no prefix is given, the global default drive is used.
- **True SEQ file handling** — `SAVE` now writes files as SEQ using `,S,W` and `LOAD` reads files as SEQ using `,S,R`. Filenames are internally expanded to DOS syntax before calling `SETNAM`.

### Disk I/O Improvements

- Centralized default drive variable used consistently across `SAVE`, `LOAD`, `DOS`, and directory listing
- Disk command logic no longer hard-codes device 8
- More predictable behavior in multi-drive setups

### Shell and UX Enhancements

- Updated HELP text for `DRIVE` command and drive-qualified `SAVE`/`LOAD` usage
- Improved banner and text coloring
- Minor formatting fixes in HELP and DOS descriptions

---

## v0.6 — REU Support and Filesystem Persistence

**Released:** February 1, 2026

This release introduces RAM Expansion Unit support for the first time, enabling persistent filesystem storage across program restarts without disk I/O.

### New Features

- **SAVEREU** — Save the entire RAM filesystem to the REU via DMA
- **LOADREU** — Restore the RAM filesystem from the REU
- **WIPEREU** — Clear the REU-stored filesystem image
- Automatic REU detection at startup with graceful fallback when no REU is present

### REU Implementation Details

- Low-level REU DMA abstraction (`reu_exec_dma`)
- Safe handling of zero-length DMA transfers
- Metadata verification after save (read-back validation)
- Heap bounds validation during load to prevent corruption
- REU presence detection uses an actual DMA round-trip test, not just register probing

### REU Storage Layout

| REU Address | Contents |
|-------------|----------|
| `$0000–$0003` | Metadata (magic byte, directory count, heap pointer) |
| `$0004–…` | Directory table |
| `$0100–…` | Heap (file contents) |

### Filesystem Improvements

- **Wildcard delete support** — `RM` now supports prefix wildcards (e.g., `RM TEST*`) with directory compaction and a count of deleted files
- **Filename validation** — Wildcard characters rejected in `WRITE`, `CP`, and `MV` with clear error messages

---

## v0.5 — Disk Bridge (SAVE/LOAD), CP/MV, and Paged Help

**Released:** January 30, 2026

This release adds the first bridge between the RAM filesystem and disk storage, along with basic Unix-style file operations.

### New Features

- **SAVE** — Save a RAM file to disk (device 8) as a PRG file via streamed KERNAL I/O
- **LOAD** — Load a disk file into the RAM filesystem by streaming bytes into the heap
- **CP** — Copy a RAM file to a new RAM file (allocates new heap space and duplicates data)
- **MV** — Rename a RAM file (directory entry rename, no data copy)
- **Paged HELP** — Help output is now split into two sections with a "press any key to continue" prompt

### Internal Updates

- Error handling for common disk failure cases (no drive, channel errors, out of heap space, directory full)
- Updated command dispatch to include SAVE, LOAD, CP, and MV

---

## v0.4 — Nano-Style Editor and Safer File Handling

**Released:** January 30, 2026

This release introduces the built-in multi-line text editor, bringing interactive file editing to the RAM filesystem for the first time.

### New Features

- **NANO command** — Multi-line nano-style editor for RAM files. Edit existing files or create new ones. Displays existing file contents before editing. Uses `.` on a single line to finish. Stores lines with CR (`$0D`) separators.

### Safer File Operations

- `WRITE` now detects existing filenames and rejects duplicates
- Improved filename parsing and validation (8-character, space-padded)

### Internal Improvements

- Added `is_nano` command matcher integrated into the command dispatcher
- Improved heap management logic when editing existing files
- Refactored filename parsing to shared buffers for consistency

---

## v0.3 — Commodore DOS Integration

**Released:** January 29, 2026

This release adds true Commodore DOS integration, transforming C64UX from a memory-only shell into a disk-capable environment.

### New Features

- **DOS command** — Send raw DOS commands to device 8 (e.g., `DOS I0`, `DOS S:FILE`, `DOS R:NEW=OLD`)
- **DOS @$ shortcut** — Display the disk directory
- **Live DOS status reporting** — Full drive status line printed after every DOS command
- **Directory listing** — Correct parsing of the directory PRG stream with block counts, filenames, file types, and free blocks remaining

### Implementation Details

- Uses pure KERNAL disk I/O routines (SETNAM, SETLFS, OPEN, CHKIN, CHRIN, READST, CLRCHN)
- Proper PETSCII handling with `$A0` (shift-space) converted to readable spaces
- Safe termination on link pointer zero and end-of-information (EOI)
- Command buffer increased from 40 to 200 characters to support longer DOS commands

### Compatibility

- Designed for true drive emulation (recommended in VICE)
- Works with standard 1541-compatible `.d64` disk images
- No JiffyDOS or DolphinDOS required — pure KERNAL implementation
- Tested on original Commodore 64 hardware (breadbin), Commodore 64 Ultimate (FPGA), and VICE emulator

---

## v0.2 — Uptime, Versioning, and Shell Improvements

**Released:** January 27, 2026

This release expands C64UX from a basic shell into a more complete Unix-style environment.

### New Features

- **UPTIME** — System uptime in `DAYS HH:MM:SS` format with accurate midnight rollover tracking
- **PWD** — Displays Unix-style working path (`/HOME/<username>`)
- **VERSION** (alias: `VER`) — System version and build information

### Shell and Prompt Improvements

- Prompt now includes the username
- Banner and `UNAME` output pull version info from centralized build variables
- Added build metadata support (`C64UX_VERSION`, `C64UX_BUILD_DATE`)

### Time and Uptime Enhancements

- Boot-time baseline tracking
- Day rollover detection using jiffy counter wrap
- Uptime correctly counts days across midnight transitions

### Command Improvements

- `CLEAR` now supports `CLS` as an alias
- Updated help text for all new commands
- Improved command dispatch order and matcher clarity

---

## Related Pages

- [Commands](Commands) — Full command reference
- [Building from Source](Building-from-Source) — How to assemble from source