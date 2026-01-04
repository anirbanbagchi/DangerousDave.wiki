# 🤝 PakFriend

**PakFriend** is a safe, defensive Python utility that installs packages from a `requirements.txt` file **one package at a time**, with **real-time logging**, **clear visibility**, and **failure isolation**.

Instead of failing fast like `pip install -r requirements.txt`, PakFriend behaves like a *patient friend*:
- It removes version locks
- Installs packages individually
- Continues even if some installs fail
- Produces a timestamped log you can audit later

Perfect for **recovering broken environments**, **migrating machines**, or **debugging dependency issues**.

---

## Why PakFriend Exists

Anyone who’s dealt with Python dependencies knows this pain:

```bash
pip install -r requirements.txt
# 💥 One failure → everything stops
```

PakFriend solves this by:
- Stripping version constraints
- Installing **each package independently**
- Logging *everything*
- Letting you see exactly what succeeded and what didn’t

---

## Features

### 📦 Safe Package Installation
- Reads from `requirements.txt`
- Removes version specifiers (`==`, `>=`, `<=`, `~=`) automatically
- Installs **top-level packages only**
- Continues installing even if some packages fail

### 📝 Full Logging (Real-Time)
- Creates a timestamped log file:
  ```text
  pip_install_MMDDYYYYHHMMSS.log
  ```
- Streams **live pip output** to:
  - Terminal
  - Log file
- UTF‑8 safe, Windows-friendly logging

### 🛡️ Defensive by Design
- Explicit confirmation prompt before installing
- Uses the **current Python interpreter** (`sys.executable`)
- No environment deletion
- No uninstall operations
- No modification of `requirements.txt`

---

## Requirements

- Python **3.x**
- `pip` available in the active Python environment
- A valid `requirements.txt` file in the same directory

Works on:
- macOS
- Linux
- Windows

(Standard library only — no external dependencies)

---

## Installation

Clone or copy the script into your project directory:

```bash
git clone <your-repo-url>
cd DangerousDave/mac_utilities
```

Ensure `requirements.txt` exists:

```bash
ls requirements.txt
```

(Optional) Make executable:

```bash
chmod +x PakFriend.py
```

---

## Usage

Run interactively:

```bash
python PakFriend.py
```

You’ll be prompted before any installation begins:

```text
Proceed with installing the cleaned package list? (yes/no):
```

---

## Example Workflow

### 1️⃣ Input (`requirements.txt`)

```text
numpy==1.26.4
pandas>=2.1.0
requests~=2.31
scipy
```

### 2️⃣ What PakFriend Installs

```text
numpy
pandas
requests
scipy
```

(version locking intentionally removed)

---

### 3️⃣ Output Summary

```text
--- Installation Summary ---
⚠️ Installation finished with 1 failures.
Failed packages:
  - scipy
```

(Log file contains full pip output for each package.)

---

## Log File Example

```text
[2026-01-04 15:42:10] --- Installing pandas ---
[2026-01-04 15:42:12] PIP OUTPUT: Collecting pandas
[2026-01-04 15:42:20] ✅ Successfully installed pandas.
```

---

## Important Notes ⚠️

- This script **does not respect version pinning**
- Intended for **environment recovery**, not reproducible builds
- For production, still use:
  ```bash
  pip install -r requirements.txt
  ```

PakFriend is for **when things are already broken**.

---

## Known Limitations

- No virtualenv creation or activation
- No dependency graph resolution
- No retry logic (yet)
- Assumes `requirements.txt` uses standard pip syntax

---

## When to Use PakFriend

✅ Rebuilding a laptop  
✅ Debugging broken installs  
✅ Migrating environments  
✅ CI troubleshooting  
❌ Production deployments  
❌ Strict version reproducibility  

---

## License

MIT License

---

## Ideas for Enhancements

If you want to extend PakFriend:
- `--dry-run` mode
- Optional backup of `requirements.txt`
- Retry failed packages
- Output JSON summary
- Virtualenv / venv auto-detection
