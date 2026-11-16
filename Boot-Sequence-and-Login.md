# Boot Sequence and Login

C64UX v0.7 introduced a structured, system-style boot process followed by user authentication. The boot sequence initializes all subsystems in order, then hands off to the login flow before the user reaches the shell prompt. (Updated in v0.8 — see Subsequent Runs for changes to the post-login setup flow.)

---

## Boot Sequence

When C64UX is loaded and run, it performs a staged initialization that mirrors the feel of a Unix-style system startup. Each subsystem is brought online in sequence with `[  OK  ]` status messages displayed to the screen, each followed by a brief delay (~0.3 seconds):

1. **`STARTING C64UX KERNEL V0.7`** — Core system initialization begins
2. **`MEMORY CHECK: 64K RAM SYSTEM`** — System memory is verified
3. **`INITIALIZING FILESYSTEM`** — The directory table is zeroed and the heap pointer is reset to `$6000` (this is where `fs_init` is called)
4. **`HEAP ALLOCATED AT $6000`** — Confirms the file content heap is ready
5. **`DETECTING HARDWARE`** — Hardware detection begins
6. **`REU: DETECTED`** or **`REU: NOT FOUND`** — The system performs a DMA round-trip test to check for a RAM Expansion Unit
7. **`LOADING DEVICE DRIVERS`** — Device driver initialization
8. **`MOUNTING /DEV/DISK (DEVICE n)`** — The default disk device is mounted (shows the current default drive as of v0.9)

Press any key during boot to skip the remaining delays (v0.9). A SPACE used to skip is discarded; any other key is kept as type-ahead for the first prompt.

Once all eight steps have completed, the screen is cleared and the C64UX banner is displayed — providing a clean transition into the setup or login prompt. The theme is applied after login, once the CONFIG file has been loaded and the saved theme value is known.

---

## Login System

After the boot sequence completes, C64UX requires the user to authenticate before entering the shell.

### First Run

On the very first launch (when no `CONFIG` file exists on the default disk device), C64UX runs a full interactive setup:

1. Enter a **username** (max 15 characters)
2. Enter a **password** (max 15 characters, with confirmation; masked with `*` as of v0.9)
3. Enter the **session date** (`YYYY-MM-DD` format)
4. Enter the **session time** (`HH:MM:SS` format)

The credentials are saved to disk as a SEQ configuration file named `CONFIG` so they persist across sessions. If any field is left blank, a default value is used.

### Subsequent Runs

On later launches, C64UX automatically loads the stored credentials from the `CONFIG` file on the default drive. As of v0.8, the CONFIG file also stores the previously selected theme and session date, so the user is only prompted for the session time before logging in:

1. Enter the **session time** (`HH:MM:SS` format)
2. Enter your **username**
3. Enter your **password** (masked with `*`)

The saved theme is applied after authentication, and the saved date is restored automatically — no re-entry needed.

If authentication succeeds, the user enters the shell with a personalized prompt displaying their username.

### Failed Login Attempts

The login system enforces a three-attempt limit. If the user fails to authenticate after three tries, C64UX returns control to Commodore BASIC via a warm start (`$A474`). The user can then re-run the program to try again.

---

## Credential Storage

Credentials are stored in a **SEQ file** named `CONFIG` on the default disk device. The file is created automatically during the first-run setup and updated whenever the user changes their password via the `PASSWD` command.

The file format is four CR-delimited fields:

1. **Username** — plain text
2. **Password** — XOR-obfuscated with key `$A5` (prevents casual plaintext inspection; not cryptographic security)
3. **Theme digit** — ASCII digit `0`, `1`, or `2` (NORMAL, DARK, GREEN)
4. **Session date** — `YYYY-MM-DD` string

Fields were added in stages across releases. v0.7 introduced username + password. v0.7.1 added password obfuscation. v0.8 added theme and date fields. If the theme and date fields are absent (old CONFIG file), C64UX defaults to NORMAL and prompts for the date at setup time.

---

## Post-Login Environment

Once authenticated, the user enters the shell with the following session state established:

- **Username** is set and displayed in the shell prompt (`USERNAME@C64UX:% `)
- **Working path** is set to `/HOME/<username>` (shown via `PWD`)
- **Session date and time** are initialized from the values entered during setup; time auto-advances via the KERNAL jiffy timer
- **Default disk device** is active (device 8) for `SAVE`, `LOAD`, and `DOS` commands
- **Theme** is restored from the CONFIG file (defaults to `NORMAL` if not saved); can be changed with the [THEME](Themes) command

From here, all [Commands](Commands) are available.

---

## Related Pages

- [Commands](Commands) — Full command reference
- [Themes](Themes) — Changing the system color scheme after login
- [RAM Filesystem](RAM-Filesystem) — How files are stored in memory during a session