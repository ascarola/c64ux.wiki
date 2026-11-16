# Commands

C64UX provides a full set of shell commands for file management, system information, disk I/O, REU persistence, and personalization. Commands are entered at the shell prompt and are case-insensitive.

---

## File Operations

### LS

List all files in the RAM filesystem.

```
LS
```

Displays the filename, size, and creation date for each entry in the directory table.

---

### STAT

Show detailed metadata for a specific file.

```
STAT <filename>
```

Displays the file's name, start address in memory, size in bytes, creation date, and creation time.

---

### CAT

Display the contents of a RAM file to the screen.

```
CAT <filename>
```

Outputs the file's text content directly to the console.

---

### WRITE

Create or overwrite a RAM-resident text file with a single line of content.

```
WRITE <filename> <content>
```

If a file with the given name already exists, its content is replaced in-place. Otherwise, a new directory entry is created and the provided text is stored in the RAM heap.

---

### NANO

Open the built-in multi-line text editor. See also: [Nano Editor](Nano-Editor)

```
NANO <filename>
```

- Opens an existing file for editing, or creates a new one if it does not exist
- If the file exists, its current contents are displayed before editing begins
- Enter text line by line
- Type a single `.` on its own line to save and exit
- Lines are stored with CR (`$0D`) separators

---

### RM

Delete one or more files from the RAM filesystem.

```
RM <filename>
RM <prefix>*
```

Supports prefix wildcards. For example, `RM TEST*` deletes all files whose names begin with `TEST`. When a wildcard pattern is used, a confirmation prompt (`DELETE MATCHING FILES? (Y/N):`) is shown before any files are deleted. Type `Y` to proceed or any other input to abort.

The deleted file's heap space is reclaimed: later files slide down to close the gap (v0.9). `MEM` shows the space freed.

---

### CP

Copy a RAM file to a new RAM file.

```
CP <source> <destination>
```

Creates a new directory entry and duplicates the source file's content in the heap.

---

### MV

Rename a RAM file.

```
MV <oldname> <newname>
```

Updates the directory entry's filename without moving data in memory.

---

### RESET

Clear the entire RAM filesystem and reclaim all heap space.

```
RESET
```

Prompts `WARNING: ALL RAM FILES WILL BE LOST. TYPE Y TO CONFIRM:` before proceeding. Type `Y` and press RETURN to confirm, or any other input to abort with no changes. As of v0.9, deleting and overwriting files reclaims their space automatically, so `RESET` is only needed to start over with an empty filesystem.

---

## Disk I/O

### SAVE

Save a RAM file to disk in SEQ format. See also: [Disk Bridging](Disk-Bridging)

```
SAVE <filename>
SAVE <device>:<filename>
```

- Writes the file to the currently selected disk drive as a sequential (SEQ) file
- Uses streamed KERNAL I/O
- An optional device number (8–11) overrides the default drive for this operation
- If the file already exists on disk, prompts `FILE EXISTS. OVERWRITE? (Y/N):` — `Y` scratches the old file and saves again (v0.9)
- Reports `SAVED TO DISK.` only after the drive confirms; otherwise shows the drive's error (v0.9)
- Wildcards (`*`, `?`) are not allowed in the disk filename

---

### LOAD

Load a SEQ file from disk into the RAM filesystem. See also: [Disk Bridging](Disk-Bridging)

```
LOAD <filename>
LOAD <device>:<filename>
```

- Reads a sequential file from disk and creates or updates a RAM directory entry
- File data is streamed directly into the RAM heap; when replacing an existing RAM file, the old copy's space is reclaimed (v0.9)
- An optional device number overrides the default drive
- If the file can't be opened, shows the drive's status (e.g. `62, FILE NOT FOUND,00,00`) (v0.9)

---

### DRIVE

Show or set the default disk device. See also: [Disk Bridging](Disk-Bridging)

```
DRIVE
DRIVE <8–11>
```

- With no argument, displays the current default device number
- With an argument, sets the default drive used by `SAVE`, `LOAD`, `DOS`, and directory operations

---

### DOS

Send a raw Commodore DOS command to the active disk drive.

```
DOS <command>
```

Passes the command string directly to the drive's command channel. Useful for operations like formatting, scratching disk files, or reading the drive error channel.

---

## REU Persistence

These commands require a RAM Expansion Unit. Systems without an REU continue to function normally — these commands will simply report that no REU is detected. See also: [REU Persistence](REU-Persistence)

### SAVEREU

Save the entire RAM filesystem (directory table and heap) to the REU via DMA.

```
SAVEREU
```

---

### LOADREU

Restore the RAM filesystem from a previously saved REU image.

```
LOADREU
```

---

### WIPEREU

Clear the REU-stored filesystem image.

```
WIPEREU
```

Prompts for confirmation before proceeding. Type `Y` to wipe the REU image or any other input to abort.

---

## User & Session

### PASSWD

Change the current user's password.

```
PASSWD
```

Prompts for a new password, then asks for it again to confirm. Input is masked with `*` (v0.9) and limited to 15 characters. Updated credentials are saved to disk.

---

### WHOAMI

Display the currently logged-in username.

```
WHOAMI
```

---

### PWD

Show the current working path.

```
PWD
```

Displays `/HOME/<username>` based on the logged-in user.

---

## System Information

### MEM

Show RAM filesystem usage (v0.9).

```
MEM
```

Example output:

```
HEAP USED: 10 BYTES
HEAP FREE: 16374 BYTES
FILES:     2 OF 8
```

The heap spans `$6000`–`$9FFF` (16,384 bytes). Before v0.9, `MEM` reported free BASIC memory, which C64UX doesn't use.

---

### DATE

Display the current session date.

```
DATE
```

The date is set during login and maintained for the session.

---

### TIME

Display the current session time.

```
TIME
```

Time auto-advances based on the KERNAL jiffy timer.

---

### UPTIME

Show how long the system has been running since boot.

```
UPTIME
```

Displays uptime in `DAYS HH:MM:SS` format. Tracks midnight rollovers accurately.

---

### UNAME

Show system and version information.

```
UNAME
```

---

### VERSION

Show version and build information.

```
VERSION
```

Alias: `VER`

---

## Display & Personalization

### THEME

View or change the system color theme. See also: [Themes](Themes)

```
THEME
THEME <name>
```

Available themes: `NORMAL`, `DARK`, `GREEN`

Themes control the border, background, and text colors. The selected theme is automatically saved to the CONFIG file on disk (on theme change or `EXIT`) and restored on the next launch.

---

### CLEAR

Clear the screen.

```
CLEAR
```

Alias: `CLS`

---

### HELP

Show all available commands with brief descriptions. Output is paged for readability.

```
HELP
```

---

## Exiting

### EXIT

Save the current configuration and return control to Commodore BASIC.

```
EXIT
```

Before returning to BASIC, `EXIT` saves the current theme and session date to the CONFIG file so they are restored on the next launch.