# Nano Editor

C64UX includes a built-in multi-line text editor inspired by GNU nano, available since v0.4. The editor allows users to create new files or modify existing ones directly within the shell, without leaving the C64UX environment.

---

## Usage

```
NANO <filename>
```

- If the file **exists**, its current contents are displayed before editing begins
- If the file **does not exist**, a new file is created

---

## Editing

Once the editor is open:

1. Type a line of text and press **RETURN** to commit it
2. Continue entering lines as needed
3. To save and exit, type a single `.` (period) on its own line and press **RETURN**

The `.` sentinel line is not included in the saved file content.

---

## Line Storage

Lines are stored sequentially in the [RAM Filesystem](RAM-Filesystem) heap using CR (`$0D`) as the separator between lines. This is consistent with standard Commodore text conventions and ensures compatibility with the `CAT` command for display and `SAVE` for writing to disk in SEQ format.

---

## Editing an Existing File

When `NANO` is called on a file that already exists in the RAM filesystem, the editor:

1. Displays the file's current contents to the screen so the user can review what is already there
2. Enters editing mode, where new input **replaces** the existing content
3. Saves the updated content back to the same directory entry when the user exits with `.`

---

## Example Session

Create a new file called `NOTES`:

```
TONY@C64UX:% NANO NOTES
```

The editor opens. Enter some text:

```
THIS IS LINE ONE
THIS IS LINE TWO
THIS IS LINE THREE
.
```

The file `NOTES` is now saved in the RAM filesystem with three lines. View it with:

```
TONY@C64UX:% CAT NOTES
THIS IS LINE ONE
THIS IS LINE TWO
THIS IS LINE THREE
```

---

## Limitations

- There is no in-place cursor movement — editing is line-by-line and append-only
- Editing an existing file replaces its contents rather than inserting into them
- File size is limited by available heap space; attempting to write past the heap ceiling (`$A000`) is detected and prints `OUT OF RAM HEAP SPACE.` rather than silently corrupting memory
- There is no undo — once `.` is entered, the new content is saved immediately
- Editing an existing file writes the new content at the top of the heap, then frees the old copy (v0.9); if the heap fills mid-edit, the original file is left unchanged

---

## Related Pages

- [Commands](Commands) — Full command reference
- [RAM Filesystem](RAM-Filesystem) — How files and the heap are structured
- [Disk Bridging](Disk-Bridging) — Saving edited files to disk with `SAVE`