# 🧹 Clear Terminal History

`clear_terminal_history.py` is a simple, interactive **macOS shell history management utility** that lets you **view and permanently clear** your terminal history for **Zsh** and **Bash**—safely and intentionally.

This tool is useful when you want to:
- Remove sensitive commands from shell history
- Inspect what’s stored before deleting it
- Fully wipe history files (not just the current session)

---

## Features

### 👀 View Shell History
- View **Zsh** history (`~/.zsh_history`)
- View **Bash** history (`~/.bash_history`)
- Automatically limits output to the **last 20 lines** for very large files to avoid terminal flooding

### 🗑️ Clear Shell History (Permanent)
- Completely truncates the selected history file
- Explicit **confirmation prompt** before deletion
- Cancelling leaves files untouched

### 🧭 Interactive Menu
Easy-to-use menu-driven interface:

```text
=== macOS Shell History Cleaner ===
1. View Zsh History
2. Clear Zsh History
3. View Bash History
4. Clear Bash History
5. Exit
```

---

## Supported Shells

| Shell | History File |
|------|--------------|
| Zsh  | `~/.zsh_history` |
| Bash | `~/.bash_history` |

> Note: This script does **not** support Fish or other shells (by design).

---

## Requirements

- macOS
- Python **3.x**
- No third‑party libraries (standard library only)

---

## Installation

Clone or copy the script into a local directory:

```bash
git clone <your-repo-url>
cd DangerousDave/mac_utilities
```

(Optional) Make executable:

```bash
chmod +x clear_terminal_history.py
```

---

## Usage

Run interactively:

```bash
./clear_terminal_history.py
```

Or:

```bash
python3 clear_terminal_history.py
```

Follow the on-screen menu prompts.

---

## Important Safety Notes ⚠️

- Clearing history is **permanent**
- There is **no undo**
- This clears the **history file**, not just the active shell session
- Your current shell may continue logging commands *after* clearing

For a full reset, you may also want to restart your terminal session.

---

## Example Output

```text
--- Content of /Users/you/.zsh_history ---
... (showing last 20 of 1842 lines) ...

git pull
python3 script.py
brew upgrade
...
-----------------------------------
```

---

## Known Limitations

- macOS only
- No Fish shell support
- Does not clear in-memory shell history (`history -c`)—file-based only
- Assumes standard history file locations

---

## Why This Exists

Sometimes you:
- Typed secrets into the terminal 😬
- Shared a screen recording
- Want a clean slate

This script gives you **visibility + control**, without dangerous one-liners.

---

## License

MIT License

---

## Possible Enhancements

If you want to extend this:
- Add Fish shell support
- Add backup-before-delete option
- Add timestamp filtering
- Add non-interactive CLI flags (`--clear zsh`, `--view bash`)
