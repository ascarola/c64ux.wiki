# RAM Filesystem

C64UX maintains a RAM-resident filesystem that serves as the primary working storage for all file operations. Files are created, edited, copied, renamed, and deleted entirely in memory. The filesystem is volatile by default — its contents are lost when the program exits — but can be preserved using [REU Persistence](REU-Persistence) or saved to disk via [Disk Bridging](Disk-Bridging).

---

## Architecture

The RAM filesystem consists of two structures:

### Directory Table

A fixed-size table with a maximum number of entries defined by `DIR_MAX` at assembly time. Each entry in the table stores the metadata for a single file.

A directory entry contains:

| Field         | Description                              |
|---------------|------------------------------------------|
| Name          | Filename, up to 8 characters (space-padded) |
| Start address | Pointer to the file's data in the heap   |
| Length        | Size of the file in bytes                |
| Date          | Creation date in `YYYY-MM-DD` format     |
| Time          | Creation time in `HH:MM:SS` format       |

### Heap

A contiguous block of RAM (`$6000`–`$9FFF`, 16 KB) used for file content storage. When a file is created or loaded, its data is written sequentially into the heap. The heap grows as files are added and shrinks as they are deleted or replaced.

---

## How Files Are Stored

File content is stored as raw bytes in the heap. Text files use CR (`$0D`) as the line separator, consistent with Commodore conventions. When a file is created with `WRITE`, edited with `NANO`, or loaded from disk with `LOAD`, the data is placed into the next available region of the heap and a directory entry is created or updated to point to it.

### Space Reclaim (v0.9)

When a file is deleted with `RM`, or replaced by `WRITE`, `NANO`, or `LOAD`, its old data is removed from the heap: everything above it slides down to close the gap, and the start addresses of the affected directory entries are updated. For overwrites, the new copy is written first and the old one is freed only after the write succeeds, so running out of heap space never damages the existing file.

---

## Filename Rules

- Maximum length: **8 characters**
- Names shorter than 8 characters are **space-padded** internally
- The `RM` command supports **prefix wildcards** (e.g., `RM TEST*` deletes all files beginning with `TEST`)

---

## File Operations

The following commands interact with the RAM filesystem directly. See [Commands](Commands) for full details.

| Command | Operation |
|---------|-----------|
| `LS`    | List all files with name, size, and date |
| `STAT`  | Show full metadata for a single file |
| `CAT`   | Display a file's contents |
| `WRITE` | Create a new file with a single line of text |
| `NANO`  | Create or edit a file using the multi-line editor |
| `RM`    | Delete one or more files (supports wildcards) |
| `CP`    | Duplicate a file under a new name |
| `MV`    | Rename a file |

---

## Volatility and Persistence

By default, the entire RAM filesystem exists only for the duration of the current C64UX session. Exiting to BASIC or resetting the machine discards all files.

Two mechanisms are available to preserve data:

### Disk Bridging

Individual files can be saved to and loaded from a Commodore disk drive in SEQ format using the `SAVE` and `LOAD` commands. This allows selective, permanent storage of important files. See [Disk Bridging](Disk-Bridging) for details.

### REU Persistence

On systems equipped with a RAM Expansion Unit, the entire filesystem — both the directory table and the heap — can be snapshot to the REU via DMA and restored later. This preserves the full working state without any disk I/O. See [REU Persistence](REU-Persistence) for details.

---

## Memory

The `MEM` command reports heap bytes used and free, and how many of the `DIR_MAX` directory slots are in use (v0.9).

---

## Related Pages

- [Commands](Commands) — Full command reference
- [Nano Editor](Nano-Editor) — Creating and editing files in the RAM filesystem
- [Disk Bridging](Disk-Bridging) — Moving files between RAM and disk
- [REU Persistence](REU-Persistence) — Snapshot and restore of the entire filesystem