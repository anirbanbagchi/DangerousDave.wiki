# all_python.py — Python Installation Scanner & Switcher (macOS + Windows)

`all_python.py` is a small, self-contained CLI utility that **scans your machine for Python installations**, shows them in a clean table (version, architecture, pip availability, vendor, aliases, location), and optionally lets you:

- **Switch your default `python` / `python3`** (via shell profile aliases on macOS, PowerShell profile functions on Windows)
- **Remove a selected Python version** (with safety guardrails to avoid deleting system/protected/active Python)

> ✅ Designed to help when you have “too many Pythons” installed (Homebrew, official installers, Conda, pyenv, Store installs, etc.) and want quick visibility + safer actions.

---

## Features

### Scan & report
- Detects Python binaries by scanning:
  - Your `PATH`
  - Common install locations (OS-specific)
- Deduplicates by resolving symlinks / real paths
- Displays:
  - **Version** (e.g., `3.12.1`)
  - **Architecture**
    - macOS: Intel / Apple Silicon / Universal (via `lipo -archs`)
    - Windows: inferred via `platform.machine()` from the executable
  - **pip availability** (`python -m pip --version`)
  - **Vendor classification**
    - macOS: macOS System, Homebrew, Official Installer, Conda, pyenv, User/Other
    - Windows: Microsoft Store, System Install, Conda, User/Other
  - **Aliases/commands** (e.g., `python3`, `python3.11`)
  - **Location** (absolute path)

### Switch default Python
- **macOS**: appends aliases to your shell config:
  - `~/.zshrc` if using zsh
  - `~/.bash_profile` otherwise
- **Windows**: appends functions to your **PowerShell profile**:
  - `function python { & 'C:\path\to\python.exe' @args }`
  - `function python3 { & 'C:\path\to\python.exe' @args }`
- Creates a timestamped backup before editing.

### Remove a Python version (guardrails included)
- Blocks removal if the target is:
  - Marked **Protected/System**
  - The **current default** Python
  - The Python interpreter **running the script**
- **macOS**:
  - Homebrew Pythons are removed via `brew uninstall python@X.Y`
  - Official installer Pythons print a safe manual command (requires root)
  - Other binaries attempt removal only if permissions allow
- **Windows**:
  - Never deletes files directly (to avoid registry/system issues)
  - Prints instructions to uninstall via **Settings > Apps > Installed Apps**

---

## Requirements

- Python 3.8+ recommended (should work on most Python 3.x versions)
- Standard library only (no third-party deps)

---

## Installation

Clone or copy the script into a folder, then make it executable (macOS/Linux):

```bash
chmod +x all_python.py
```

Run it:

```bash
./all_python.py
# or
python3 all_python.py
```

> Tip: On macOS, if Gatekeeper blocks execution, run with `python3 all_python.py` instead.

---

## Usage

When you run the script, you’ll see:

1. A scan message
2. A table of detected Python installations
3. An action menu

### Actions
- `S` — Switch Default
- `R` — Remove Version
- `E` (or Enter) — Exit

Example flow:

```text
Scanning system for Python installations...

#  VERSION   ARCH           PIP  VENDOR      ALIASES            LOCATION
[1] 3.12.1   Universal      Yes  Homebrew    python3, python3.12 /opt/homebrew/bin/python3.12 (Current Default)
[2] 3.11.7   Apple Silicon  Yes  Official... python3.11          /Library/Frameworks/Python.framework/Versions/3.11/bin/python3.11
...

Actions:
[S] Switch Default  [R] Remove Version  [E] Exit
>
```

---

## What “Switch Default” actually does

### macOS
Appends something like this to your `~/.zshrc` (or `~/.bash_profile`):

```bash
# --- Python Selection (Updated 20260104-153012) ---
alias python="/opt/homebrew/bin/python3.12"
alias python3="/opt/homebrew/bin/python3.12"
```

Apply changes:

```bash
source ~/.zshrc
# or
source ~/.bash_profile
```

### Windows (PowerShell)
Appends something like this to your PowerShell profile:

```powershell
# --- Python Selection (Updated 20260104-153012) ---
function python { & 'C:\Path\To\python.exe' @args }
function python3 { & 'C:\Path\To\python.exe' @args }
# ----------------------------------------------
```

Then **restart PowerShell**.

---

## Safety notes

- The script intentionally labels some installs as **Protected** (e.g., macOS system Python, Microsoft Store alias) and blocks deletion.
- It also prevents you from removing:
  - The currently selected default
  - The interpreter that is executing the script right now

Still, always read prompts carefully—especially before uninstalling.

---

## Known limitations / behavior

- Scanning is limited to `PATH` entries + a handful of common directories. If your Python is installed somewhere unusual, it might not appear.
- Version detection relies on `python --version`. If an executable is broken or misconfigured, it may be skipped.
- On macOS, architecture detection uses `lipo`; if unavailable or failing, it may show `Unknown`.
- On Windows, the script avoids PATH edits (by design). It uses PowerShell profile overrides instead.

---

## Troubleshooting

### “I switched default but `python` still points to the old one”
- Make sure you:
  - `source ~/.zshrc` (macOS), or restart your terminal
  - Restart PowerShell (Windows)
- Also check if you have other aliases or `pyenv` shims earlier in your shell startup.

### Homebrew uninstall failed
- Ensure Homebrew is installed and accessible:
  ```bash
  brew --version
  ```
- You can also uninstall manually:
  ```bash
  brew uninstall python@3.12
  ```

---

## Contributing

PRs welcome. Ideas:
- Add Linux support (paths, vendors, architecture detection)
- Detect `pyenv` versions more explicitly
- Improve deduping and wrapper/shim detection

---

## License

Choose a license for your repo (MIT is common for small utilities). If you want, I can generate `LICENSE` too.
