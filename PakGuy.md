# 📦 PakGuy

**PakGuy** is a simple, reliable Python utility that generates a `requirements.txt` file from your **current Python environment** using `pip freeze`.

Think of PakGuy as the *other half* of environment recovery:
- **PakGuy** → captures what you have
- **PakFriend** → safely reinstalls it elsewhere

---

## What PakGuy Does

PakGuy performs one focused job, cleanly and safely:

1. Runs `pip freeze` using the **active Python interpreter**
2. Captures all installed packages with **exact versions**
3. Writes them to a standard `requirements.txt`
4. Prints a clear summary and next-step instructions

No prompts. No side effects. No environment changes.

---

## Features

### 🧾 Accurate Environment Capture
- Uses:
  ```bash
  python -m pip freeze
  ```
- Ensures the package list matches the **exact interpreter** you ran the script with
- Captures all installed packages and versions

### 🛡️ Safe by Design
- Read-only operation
- No installs, upgrades, or removals
- Does **not** modify existing environments

### 📍 Clear Feedback
- Absolute path to the generated file
- Total package count
- Copy-paste-ready reinstall command

---

## Requirements

- Python **3.x**
- `pip` available in the active environment
- Works on:
  - macOS
  - Linux
  - Windows

(Standard library only)

---

## Installation

Clone or copy the script into any directory:

```bash
git clone <your-repo-url>
cd DangerousDave/mac_utilities
```

(Optional) Make executable:

```bash
chmod +x PakGuy.py
```

---

## Usage

Run using the Python environment you want to capture:

```bash
python PakGuy.py
```

This will create:

```text
requirements.txt
```

in the **current directory**.

---

## Example Output

```text
Starting process to generate requirements.txt...

✅ Successfully generated package list!
File created: /Users/anirban/project/requirements.txt
----------------------------------------------------------------------
The file contains 47 packages.
To reinstall these packages later in a new environment, use this command:
   pip install -r requirements.txt
----------------------------------------------------------------------
```

---

## Typical Workflow

### 📌 Capture an environment

```bash
python PakGuy.py
```

### 📦 Reinstall elsewhere

```bash
pip install -r requirements.txt
```

Or, for broken environments:

```bash
python PakFriend.py
```

---

## Important Notes ⚠️

- Output is **fully version-pinned**
- Best suited for:
  - Environment backups
  - Machine migration
  - Debugging dependency drift
- For reproducible production builds, consider:
  - `pip-tools`
  - Poetry
  - Conda lock files

PakGuy keeps things **simple and transparent**.

---

## Known Limitations

- No filtering of dev vs prod dependencies
- No environment metadata (Python version, OS)
- Assumes `pip freeze` output is valid

---

## Why This Exists

Sometimes you just want:

> “Give me *exactly* what’s installed right now.”

PakGuy does exactly that — nothing more, nothing less.

---

## License

MIT License

---

## Ideas for Enhancements

If you want to extend PakGuy:
- Add output filename flag (`--output my_reqs.txt`)
- Add Python version header comment
- Add virtualenv / conda environment name detection
- Add JSON export
