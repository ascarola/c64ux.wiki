# Disk Bridging

C64UX supports direct bridging between the [RAM Filesystem](RAM-Filesystem) and Commodore disk drives, allowing files to be saved to and loaded from physical or emulated disk storage. This feature was introduced in v0.5, with SEQ file support and configurable default devices added in v0.6.1.

---

## Overview

The RAM filesystem is volatile — files exist only in memory for the duration of the session. Disk bridging provides a way to persist individual files by writing them to a Commodore disk drive as **sequential (SEQ) files** and reading them back later.

All disk I/O uses streamed KERNAL routines, so no ROM patching or custom drive code is required. Any standard Commodore serial bus drive (1541, 1571, 1581, or modern equivalents like SD2IEC and Ultimate 64 virtual drives) is supported.

---

## SAVE

Write a RAM file to disk in SEQ format.

```
SAVE <filename>
SAVE <device>:<filename>
```

- The file must already exist in the RAM filesystem
- The file is written to the currently selected default drive
- An optional device number (8–11) can be specified to override the default for this single operation
- The file is stored on disk as a SEQ (sequential) file type
- If a file with that name already exists on disk, C64UX asks `FILE EXISTS. OVERWRITE? (Y/N):`. `Y` scratches the old file and saves again; any other answer aborts (v0.9)
- Success (`SAVED TO DISK. 00, OK,00,00`) is reported only after the drive confirms the write; errors such as `72, DISK FULL` are shown instead (v0.9)
- Wildcards (`*`, `?`) are rejected in the disk filename so an overwrite can never scratch other files

### Example

Save a file called `NOTES` to the default drive:

```
TONY@C64UX:% SAVE NOTES
```

Save the same file to device 9 instead:

```
TONY@C64UX:% SAVE 9:NOTES
```

---

## LOAD

Read a SEQ file from disk into the RAM filesystem.

```
LOAD <filename>
LOAD <device>:<filename>
```

- Creates a new directory entry in the RAM filesystem, or updates an existing one if a file with the same name already exists (the old copy's heap space is reclaimed, v0.9)
- File data is streamed directly from disk into the RAM heap
- An optional device number overrides the default drive for this single operation
- If the drive can't open the file, its status is shown (e.g. `62, FILE NOT FOUND,00,00`) (v0.9)

### Drive Status (v0.9)

The KERNAL `OPEN` call succeeds even when the drive refuses a file, so C64UX reads the drive's command/error channel (15) after opening and again after closing. The status always comes from the drive actually used, including a `9:` style override. Channel 15 is opened before the data file and closed after it, because on CBM drives closing the command channel closes every open file.

### Example

Load a file called `NOTES` from the default drive:

```
TONY@C64UX:% LOAD NOTES
```

Load from device 10:

```
TONY@C64UX:% LOAD 10:NOTES
```

---

## Default Drive Selection

The `DRIVE` command controls which disk device is used by default for all disk operations.

```
DRIVE
DRIVE <8–11>
```

- With no argument, displays the current default device number
- With a device number, sets the new default
- The default drive is used by `SAVE`, `LOAD`, `DOS`, and directory operations unless overridden with a per-command device prefix

The Commodore 64 supports serial bus devices numbered 8 through 11. Device 8 is the conventional default for a single-drive setup.

### Example

Check the current default:

```
TONY@C64UX:% DRIVE
DEFAULT DRIVE: 8
```

Switch to device 9:

```
TONY@C64UX:% DRIVE 9
```

---

## DOS Command

For operations beyond simple file save and load, the `DOS` command sends raw Commodore DOS commands directly to the active drive's command channel.

```
DOS <command>
```

This is useful for tasks such as:

- Reading the drive error channel (`DOS` with no argument, if supported)
- Scratching (deleting) files on disk
- Formatting disks
- Renaming disk files

### Example

Scratch a file called `OLDFILE` from the disk:

```
TONY@C64UX:% DOS S0:OLDFILE
```

---

## File Format

Files are stored on disk using the Commodore **SEQ (sequential)** file type. SEQ files are simple byte streams with no internal structure imposed by the drive — they store exactly what C64UX writes, which is the raw file content from the RAM heap. Text files use CR (`$0D`) line separators, consistent with Commodore conventions.

This means files saved by C64UX can also be read by other Commodore software that understands SEQ files, and SEQ files created by other programs can be loaded into C64UX.

---

## Multiple Drives

C64UX supports up to four disk devices (8, 9, 10, 11) on the serial bus. The per-command device prefix syntax makes it straightforward to work with files across multiple drives without constantly changing the default:

```
TONY@C64UX:% SAVE 8:BACKUP
TONY@C64UX:% LOAD 9:CONFIG
TONY@C64UX:% DOS S0:TEMP
```

The default drive (set via `DRIVE`) is used whenever no device prefix is specified.

---

## Related Pages

- [Commands](Commands) — Full command reference
- [RAM Filesystem](RAM-Filesystem) — How files are stored in memory
- [REU Persistence](REU-Persistence) — An alternative persistence method that snapshots the entire filesystem