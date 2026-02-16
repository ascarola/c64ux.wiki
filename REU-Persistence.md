# REU Persistence

C64UX includes optional support for the Commodore **RAM Expansion Unit (REU)**, allowing the entire RAM filesystem to be preserved across program exits or system restarts without any disk I/O. This feature was introduced in v0.6.

---

## Overview

The [RAM Filesystem](RAM-Filesystem) is volatile by default — exiting C64UX or resetting the machine discards all files. While individual files can be persisted to disk via [Disk Bridging](Disk-Bridging), the REU provides a faster alternative that captures the **entire filesystem state** in a single operation.

The REU sits outside the C64's main 64KB address space and retains its contents as long as the unit remains powered. This makes it ideal for preserving a working session across multiple runs of C64UX without the overhead of saving and loading individual files from disk.

---

## How It Works

C64UX uses the REU's **DMA (Direct Memory Access)** transfer capability to copy data between main RAM and expansion RAM. Two structures are transferred:

1. **Directory table** — All file metadata (names, addresses, sizes, dates, times)
2. **Heap** — All file content stored in the RAM filesystem

When saving, both structures are copied from main RAM into the REU. When restoring, the process is reversed — the REU image is copied back into main RAM, and the filesystem is immediately available exactly as it was when saved.

---

## Commands

### SAVEREU

Save the entire RAM filesystem to the REU.

```
SAVEREU
```

Copies the directory table and heap from main RAM to the REU via DMA. This is a fast, single-operation snapshot of the complete filesystem state.

### LOADREU

Restore the RAM filesystem from a previously saved REU image.

```
LOADREU
```

Copies the directory table and heap back from the REU into main RAM. After restoration, all files are available as if they had never been lost — `LS`, `CAT`, `NANO`, and all other file commands work immediately.

### WIPEREU

Clear the REU-stored filesystem image.

```
WIPEREU
```

Erases the saved filesystem data in the REU. Use this to free up the REU or to ensure a clean state before saving a new snapshot.

---

## Detection

During the [boot sequence](Boot-Sequence-and-Login), C64UX checks for the presence of an REU. The detection result is displayed as part of the startup messages.

- If an REU is found, the `SAVEREU`, `LOADREU`, and `WIPEREU` commands are fully functional
- If no REU is detected, these commands report that no REU is available — the system continues to operate normally with all other features intact

---

## Use Cases

### Session Preservation

Save the filesystem at the end of a session with `SAVEREU`, exit to BASIC or run other programs, then re-launch C64UX and restore with `LOADREU` to pick up exactly where you left off.

### Quick Backup Before Changes

Before making significant edits or deletions, snapshot the current state with `SAVEREU`. If something goes wrong, restore the previous state with `LOADREU`.

### Disk-Free Workflows

On systems with an REU but no disk drive attached, REU persistence provides the only way to preserve files across sessions. This is useful for cartridge-based or tape-only setups with an REU installed.

---

## REU vs. Disk Bridging

Both mechanisms preserve data, but they serve different purposes:

| | REU Persistence | Disk Bridging |
|---|---|---|
| **Scope** | Entire filesystem (all files at once) | Individual files |
| **Speed** | Very fast (DMA transfer) | Slower (serial bus I/O) |
| **Storage** | REU RAM (volatile — power-dependent) | Disk (permanent) |
| **Requires** | RAM Expansion Unit | Disk drive (device 8–11) |
| **Best for** | Session snapshots, quick saves | Long-term storage, file exchange |

For maximum protection, both can be used together — `SAVEREU` for fast session snapshots during work, and `SAVE` to disk for permanent archival of important files.

---

## Compatibility

REU support has been tested with:

- **Physical REU hardware** (1700, 1764, 1750 and compatible expansions)
- **Ultimate 64** built-in REU emulation
- **VICE emulator** with REU emulation enabled

Systems without an REU are fully supported — the feature is purely optional and its absence does not affect any other functionality.

---

## Related Pages

- [Commands](Commands) — Full command reference
- [RAM Filesystem](RAM-Filesystem) — How the in-memory filesystem is structured
- [Disk Bridging](Disk-Bridging) — Saving individual files to disk as an alternative persistence method