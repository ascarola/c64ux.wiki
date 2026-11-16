# Architecture

C64UX is structured as a set of cleanly separated subsystems, all written in 6502 assembly and assembled as a single file (`c64ux.asm`) using ACME. The system runs within the Commodore 64's standard memory map, relies exclusively on KERNAL routines for all I/O, and requires no ROM patching.

This page describes the high-level design, memory layout, subsystem responsibilities, and data flow — all sourced directly from the v0.9 codebase.

---

## Memory Map

C64UX loads at the standard BASIC start address and uses the following memory regions:

### Program and Data Layout

| Address | Region | Description |
|---------|--------|-------------|
| `$0200` | `LINEBUF` | 200-byte command input buffer (shared with BASIC input area) |
| `$0801` | BASIC stub | Two-line BASIC loader: `SYS 2064` |
| `$0810` | Program entry | `jmp start` — actual code begins here |
| `$0810`–… | Code + data | All subsystem code, command handlers, text constants, and variables |
| (after code) | `DIR_TABLE` | Fixed-size directory table: 8 entries × 30 bytes = 240 bytes |
| (after dir) | State variables | Heap pointer, session state, scratch buffers, clock state, uptime counters |
| `$6000` | `FS_HEAP_BASE` | Heap for file content storage, growing upward as files are added |

### Zero-Page Pointers

C64UX uses three pairs of zero-page pointer aliases for indirect addressing:

| Pointer | Address | Typical Use |
|---------|---------|-------------|
| `ZPTR` | `$F9/$FA` | String printing (`print_z`) |
| `PTR` | `$FB/$FC` | General-purpose data pointer |
| `DPTR` | `$FD/$FE` | Directory entry pointer |

These are aliased (not allocated) — C64UX shares the upper zero-page area that BASIC and KERNAL leave available for user programs.

### REU Memory Layout

When REU persistence is used, the filesystem is mirrored into expansion RAM via DMA:

| REU Address | Contents | Size |
|-------------|----------|------|
| `$0000–$0003` | Metadata: magic byte (`$C6`), `DIR_COUNT`, heap pointer (lo/hi) | 4 bytes |
| `$0004–…` | `DIR_TABLE` (directory entries) | `DIR_MAX` × `DIR_ENTRY_SIZE` bytes |
| `$0100–…` | Heap contents | `fs_heap` − `FS_HEAP_BASE` bytes |

The magic byte `$C6` is used to validate that a saved image exists. On `LOADREU`, the metadata is read first and verified before restoring the directory and heap.

---

## Filesystem Internals

### Directory Table

The directory table is a fixed-size array defined by `DIR_MAX` (currently **8** entries). Each entry is `DIR_ENTRY_SIZE` (**30**) bytes with the following layout:

| Offset | Field | Size | Description |
|--------|-------|------|-------------|
| 0 | Name | 8 bytes | Filename, space-padded to `DIR_NAME_LEN` |
| 8 | Start address | 2 bytes | Pointer into the heap (lo/hi) |
| 10 | Length | 2 bytes | File size in bytes (lo/hi) |
| 12 | Date | 10 bytes | Creation date string `YYYY-MM-DD` |
| 22 | Time | 8 bytes | Creation time string `HH:MM:SS` |

`DIR_COUNT` tracks the number of active entries. When a file is deleted with `RM`, the table is compacted by shifting subsequent entries down, and the file's heap space is reclaimed (see below).

### Heap

File content is stored in a contiguous heap starting at `FS_HEAP_BASE` (`$6000`). The heap pointer (`fs_heap_lo`/`fs_heap_hi`) tracks the next free byte and advances as files are created or loaded. Text files use CR (`$0D`) as the line separator.

The heap grows upward from `FS_HEAP_BASE` (`$6000`) to `FS_HEAP_END` (`$A000`, where BASIC ROM begins). An assembly-time `!if` check fails the build if code or data ever grows past `FS_HEAP_BASE`.

As of v0.9, `fs_reclaim` compacts the heap whenever a file is deleted (`RM`) or replaced (`WRITE`, `NANO`, `LOAD`): bytes above the freed block slide down, `fs_heap` drops by the block's length, and every directory entry whose start was above the block is adjusted. Callers record the old block with `fs_mark_old` and call `fs_reclaim` only after the new data has been committed, so a heap-full abort never damages the existing file.

---

## Subsystems

### Boot (`boot_sequence`)

Performs staged initialization with timed status messages (approximately 0.3 seconds each, using an 18-jiffy busy wait via `RDTIM`). Calls `fs_init` to zero the directory table and reset the heap pointer, then calls `reu_detect` to check for a RAM Expansion Unit. Clears the screen and applies the default theme before displaying the banner.

### Authentication (`setup`, `login_prompt`, `load_config`, `save_config`)

On first run (no `CONFIG` file found on disk), prompts for username, password, session date, and session time, then saves credentials to a SEQ file named `CONFIG` on the default drive using `@:CONFIG,S,W`. On subsequent runs, loads `CONFIG,S,R`, restores the saved theme and date, and authenticates the user. Three failed attempts jump to the BASIC warm start at `$A474`. Maximum username and password length is 15 characters (16 bytes including null terminator); `read_line_cred` truncates usernames consistently, and passwords are read with `read_line_masked`, which uses `GETIN` and echoes `*` (v0.9).

The CONFIG file format is four CR-delimited fields: (1) username (plain text), (2) password (XOR-obfuscated, key `$A5`), (3) theme digit (`0`=NORMAL, `1`=DARK, `2`=GREEN), (4) session date (`YYYY-MM-DD`). The theme and date fields are written by `save_config`, which is called by `cmd_theme` on theme change and by `cmd_exit` on `EXIT`. If the CONFIG file contains only two fields (older format), the optional fields are simply absent — `READST` bit 6 (EOI) is used to detect end of file so reading stops gracefully.

### Console (`main_loop`, `exec_cmd`, `read_line`)

The main shell loop: prints the prompt (`USERNAME@C64UX:% `), reads a line into `LINEBUF` via KERNAL `CHRIN` (the screen editor handles DEL and cursor keys), normalizes the command keyword to uppercase, and dispatches through a chain of `is_*` command matchers. Each matcher checks `LINEBUF` character by character and returns carry set on match. The dispatch chain tests all commands in a fixed order; if none match, the unknown command message is printed.

Input normalization (`normalize_cmd`) scans `LINEBUF` up to the first space or null, converting two PETSCII case variants to standard uppercase: lowercase `$61–$7A` (subtract `$20`) and shifted uppercase `$C1–$DA` (subtract `$80`). Only the command keyword is normalized; argument text is left unchanged.

### Filesystem (`fs_init`, `cmd_ls`, `cmd_stat`, `cmd_cat`, `cmd_write`, `cmd_rm`, `cmd_cp`, `cmd_mv`)

Manages the directory table and heap. `fs_init` zeros the directory, resets `DIR_COUNT`, and sets the heap pointer back to `$6000`. File operations use `NAMEBUF` (an 8-byte space-padded scratch buffer) for filename matching. The `RM` command supports prefix wildcards by comparing only `rm_wildcard_len` bytes of the name and restarting the scan after each deletion to handle table compaction.

Timestamps are applied to directory entries via `fs_stamp_entry_datetime`, which reads the current jiffy clock, converts to `HH:MM:SS`, and copies both `DATE_STR` and `CUR_TIME` into the entry.

### Editor (`cmd_nano`)

The nano editor maintains state in dedicated variables: `nano_existing` (new vs. existing file flag), `nano_old_start_lo/hi` and `nano_old_len_lo/hi` (for tracking the previous file data), and `NANONAME` (8-byte filename buffer). Text is read line by line into the heap, with each line terminated by CR (`$0D`). A single `.` on its own line signals end of input.

### Disk I/O (`cmd_save`, `cmd_load`, `cmd_dos`, `cmd_drive`)

All disk operations use streamed KERNAL I/O. Filenames are expanded in the `DOSFNAME` buffer (20 bytes) by appending `,S,W` or `,S,R` for SEQ file access. The global `default_drive` variable (initialized to device 8) is used unless a per-command override is parsed from the `device:filename` syntax. Drive numbers 8–11 are supported.

As of v0.9, `SAVE` and `LOAD` open the command channel (15) with `cmdch_open` *before* the data file, read status with `cmdch_read` after `OPEN` and after `CLOSE`, and close 15 last — on CBM drives, closing channel 15 closes every open file. KERNAL `OPEN` succeeds even when the drive refuses a file, so this is how `62, FILE NOT FOUND`, `63, FILE EXISTS`, and `72, DISK FULL` are detected. `ST` (`$90`) is cleared after each status read because the KERNAL accumulates status bits.

The DOS command passes raw strings to the drive's command channel. Directory listing (`DOS @$`) parses the PRG-format directory stream, handling PETSCII `$A0` shift-space padding and terminating on link pointer zero or EOI.

### REU (`reu_detect`, `cmd_savereu`, `cmd_loadreu`, `cmd_wipereu`)

REU detection uses a DMA round-trip test: writes byte `$A5` to REU address `$000FF`, reads it back, and checks for match. This is more reliable than simply probing registers. The `reu_exec_dma` abstraction refuses zero-length transfers (which would trigger a 64KB DMA on real hardware).

`SAVEREU` writes metadata, directory, and heap as three separate DMA transfers, then reads back the metadata for verification. `LOADREU` reads metadata first, validates the magic byte, and restores the directory and heap. `WIPEREU` simply zeros the metadata block to invalidate the image.

### Time (`set_clock_from_time_str`, `build_cur_time`, `cmd_uptime`)

The clock subsystem converts the user-entered time string to jiffies using multi-precision arithmetic (hours × 3600 + minutes × 60 + seconds, then × `TICKS_PER_SEC`), and sets the KERNAL jiffy clock via `SETTIM`. Time display reads the clock via `RDTIM` and converts back through 24-bit division.

Uptime tracking stores the boot-time seconds (`BOOT_SEC_LO/HI`) and monitors the jiffy counter for midnight rollovers by comparing against `LAST_JLO/JMID/JHI`. Day rollovers increment `UP_DAYS_LO/HI`. `TICKS_PER_SEC` is 60 on both NTSC and PAL: the KERNAL programs CIA #1 Timer A differently for each standard so the jiffy clock runs at ~60 Hz either way (see issue #6).

### Theming (`apply_theme`, `cmd_theme`)

Three themes are stored as lookup tables indexed by `theme_mode` (0=NORMAL, 1=DARK, 2=GREEN):

| Theme | Border (`$D020`) | Background (`$D021`) | Text (`$0286`) |
|-------|-------------------|----------------------|----------------|
| NORMAL | 14 (light blue) | 6 (blue) | 1 (white) |
| DARK | 0 (black) | 0 (black) | 15 (light gray) |
| GREEN | 0 (black) | 0 (black) | 5 (green) |

`theme_mode` is loaded from the CONFIG file after authentication (defaults to 0 if not present) and applied after the banner to prevent PETSCII color control codes from overriding the selected colors. `cmd_theme` calls `save_config` after a theme change so the selection is written back to disk immediately. `cmd_exit` also calls `save_config` before returning to BASIC.

---

## KERNAL Entry Points

C64UX uses the following standard KERNAL routines:

| Routine | Address | Purpose |
|---------|---------|---------|
| `CHRIN` | `$FFCF` | Read byte from current input channel |
| `CHROUT` | `$FFD2` | Write byte to current output channel |
| `RDTIM` | `$FFDE` | Read jiffy clock (A=lo, X=mid, Y=hi) |
| `SETTIM` | `$FFDB` | Set jiffy clock (A=lo, X=mid, Y=hi) |
| `SETNAM` | `$FFBD` | Set filename for disk I/O |
| `SETLFS` | `$FFBA` | Set logical file number, device, secondary address |
| `OPEN` | `$FFC0` | Open a logical file |
| `CLOSE` | `$FFC3` | Close a logical file |
| `CHKIN` | `$FFC6` | Set input channel |
| `CHKOUT` | `$FFC9` | Set output channel |
| `CLRCHN` | `$FFCC` | Restore default I/O channels |
| `READST` | `$FFB7` | Read I/O status word |

No custom drive code, ROM patches, or accelerator routines (JiffyDOS, DolphinDOS) are used.

---

## Command Dispatch

The `exec_cmd` routine implements a linear dispatch chain. After skipping leading spaces and normalizing the buffer to uppercase, it tests each command via an `is_*` matcher that compares `LINEBUF` character by character. Each matcher returns carry set (match) or carry clear (no match). The dispatch order is:

```
HELP → DOS → ECHO → LS → CAT → STAT → RM → MEM → UNAME → VERSION →
EXIT → WRITE → WHOAMI → DATE → TIME → UPTIME → PWD → NANO → CLEAR →
DRIVE → SAVE → LOAD → LOADREU → SAVEREU → WIPEREU → CP → MV →
PASSWD → RESET → THEME → (unknown)
```

Matchers require the keyword to be followed by end-of-line or a space, so a shorter keyword like `LOAD` never matches `LOADREU` regardless of order, and arguments can follow the command keyword.

---

## Design Principles

**No ROM patching.** C64UX operates entirely within the standard KERNAL and BASIC environment. The BASIC stub at `$0801` provides `SYS 2064` for clean loading and execution.

**Single-file source.** All subsystems — boot, auth, console, filesystem, editor, disk I/O, REU, time, and theming — live in one assembly file with clear section headers and comments. No external includes or linked libraries.

**Graceful degradation.** Optional hardware (disk drives, REU) is detected at boot. Commands that depend on unavailable hardware report clear errors without affecting the rest of the system.

**KERNAL-first I/O.** All disk and screen I/O goes through documented KERNAL routines, ensuring broad compatibility across original hardware (breadbin, C64C), FPGA recreations (Ultimate 64), and emulators (VICE).

**Volatile by default, persistent by choice.** The RAM filesystem is ephemeral unless the user explicitly saves to disk or REU. This keeps the system simple and predictable.

**Reclaim on delete.** Up to v0.8, heap space from deleted files was never reclaimed ("leak by design"). Since v0.9, deletes and overwrites compact the heap immediately, trading a short memory move for never running out of space due to churn.

---

## Related Pages

- [RAM Filesystem](RAM-Filesystem) — User-facing filesystem documentation
- [Disk Bridging](Disk-Bridging) — SAVE/LOAD and DOS command details
- [REU Persistence](REU-Persistence) — DMA snapshot and restore workflow
- [Boot Sequence and Login](Boot-Sequence-and-Login) — Startup and authentication flow
- [Building from Source](Building-from-Source) — Assembling with ACME