# Themes

C64UX v0.7 introduced simple system-wide color themes, allowing the user to personalize the look of the shell environment. Themes are applied after the banner display to avoid PETSCII color conflicts during boot.

---

## THEME Command

```
THEME
THEME <name>
```

- With no argument, displays the currently active theme
- With a theme name, switches to that theme immediately

---

## Available Themes

### NORMAL

The default Commodore 64 color scheme.

| Element    | Color      |
|------------|------------|
| Border     | Light blue |
| Background | Blue       |
| Text       | Light blue |

This is the standard look familiar to any C64 user.

### DARK

A subdued, low-contrast theme suited for extended use.

| Element    | Color |
|------------|-------|
| Border     | Black |
| Background | Black |
| Text       | Gray  |

### GREEN

A monochrome terminal aesthetic inspired by classic green-phosphor CRT monitors.

| Element    | Color |
|------------|-------|
| Border     | Black |
| Background | Black |
| Text       | Green |

---

## Behavior

- **Persisted across sessions:** As of v0.8, the selected theme is saved to the CONFIG file on disk whenever the theme is changed or the user exits with `EXIT`. On the next launch, the saved theme is restored automatically after login.
- **Applied after banner:** Themes are applied after the boot sequence and banner are displayed. This prevents PETSCII control codes in the banner from conflicting with the selected color values.
- **Immediate effect:** Switching themes takes effect instantly — the border, background, and text colors update as soon as the command is entered.

---

## Examples

Display the current theme:

```
THEME
```

Switch to the green terminal look:

```
THEME GREEN
```

Return to the default scheme:

```
THEME NORMAL
```

---

## Related Pages

- [Commands](Commands) — Full command reference
- [Boot Sequence and Login](Boot-Sequence-and-Login) — How the system starts up before theming is available