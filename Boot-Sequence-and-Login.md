#Boot Sequence and Login

C64UX v0.7 introduced a structured, system-style boot process followed by user authentication. The boot sequence initializes all subsystems in order, then hands off to the login flow before the user reaches the shell prompt.

---

## Boot Sequence

When C64UX is loaded and run, it performs a staged initialization that mirrors the feel of a Unix-style system startup. Each subsystem is brought online in sequence with status messages displayed to the screen:

1. **Kernel startup** — Core system initialization begins
2. **Memory and heap initialization** — The RAM filesystem heap is prepared and zeroed
3. **Filesystem setup** — The directory table is initialized with empty entries
4. **Device detection** — Disk drives on the serial bus are identified
5. **REU detection** — The system checks for the presence of a RAM Expansion Unit

Once all subsystems have reported in, the screen is cleared and the C64UX banner is displayed, providing a clean transition into the login prompt.

---

## Login System

After the boot sequence completes, C64UX requires the user to authenticate before entering the shell.

### First Run

On the very first launch (when no credential file exists on disk), C64UX prompts the user to create an account:

1. Enter a **username**
2. Enter a **password**

The credentials are saved to disk as a SEQ configuration file so they persist across sessions. The password is lightly obfuscated before storage — it is not saved in plaintext.

### Subsequent Runs

On later launches, C64UX automatically loads the stored credentials from disk and presents a login prompt:

1. Enter your **username**
2. Enter your **password**

If authentication succeeds, the user enters the shell with a personalized prompt displaying their username.

### Failed Login Attempts

The login system enforces a three-attempt limit. If the user fails to authenticate after three tries, C64UX returns control to Commodore BASIC. The user can then re-run the program to try again.

---

## Credential Storage

Credentials are stored in a **SEQ file** on the default disk device. The file is created automatically during the first-run setup and updated whenever the user changes their password via the `PASSWD` command.

The password is lightly obfuscated before being written to disk. This is not intended as strong encryption — the Commodore 64 has limited resources for cryptographic operations — but it prevents casual inspection of the raw file from revealing the password in plain text.

---

## Post-Login Environment

Once authenticated, the user enters the shell with the following session state established:

- **Username** is set and displayed in the shell prompt
- **Working path** is set to `/HOME/<username>` (shown via `PWD`)
- **Session date and time** are initialized (the date is entered during first-run setup; time advances via the KERNAL jiffy timer)
- **Default disk device** is active for `SAVE`, `LOAD`, and `DOS` commands
- **Theme** is set to `NORMAL` (can be changed with the [THEME](Themes) command)

From here, all [Commands](Commands) are available.

---

## Related Pages

- [Commands](Commands) — Full command reference
- [Themes](Themes) — Changing the system color scheme after login
- [RAM Filesystem](RAM-Filesystem) — How files are stored in memory during a session