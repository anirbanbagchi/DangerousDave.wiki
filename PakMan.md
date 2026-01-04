# 📦 PakMan

**PakMan** is a robust, safety‑first Python package updater that helps you **inspect, filter, and upgrade outdated packages** in your current Python environment—without blindly running `pip install --upgrade`.

It is designed for developers who want:
- Clear visibility into what will be upgraded
- Guardrails around global installs
- Dry‑runs before making changes
- A clean, readable upgrade experience

---

## What PakMan Does

PakMan wraps `pip list --outdated` and `pip install --upgrade` with:
- Better output
- Safety warnings
- Optional confirmations
- Filtering and simulation support

In short:

> **See first. Decide. Then upgrade.**

---

## Features

### 🔍 Outdated Package Discovery
- Uses:
  ```bash
  python -m pip list --outdated --format=json
  ```
- Displays a clean table:
  - Package name
  - Current version
  - Latest version

### 🛡️ Virtual Environment Awareness
- Detects whether you are running inside a **virtual environment**
- Warns loudly if you are about to upgrade **global/system packages**

```text
⚠️  WARNING: You are NOT running in a virtual environment.
```

(No blocking—just informed consent.)

---

### ⚙️ Flexible Upgrade Controls

| Feature | Description |
|------|-------------|
| `--check-only` | List outdated packages and exit |
| `--dry-run` | Print upgrade command without executing |
| `-y / --yes` | Skip confirmation prompt |
| `--exclude` | Exclude one or more packages from upgrade |

---

### 🎯 Selective Upgrades
Exclude problematic or pinned packages:

```bash
python PakMan.py --exclude numpy pandas
```

---

### 🧪 Dry‑Run Mode (Highly Recommended)

```bash
python PakMan.py --dry-run
```

Output example:

```text
[DRY-RUN] Would execute:
python -m pip install --upgrade requests flask
```

---

## Requirements

- Python **3.9+** recommended
- `pip` available in the active environment
- Works on:
  - macOS
  - Linux
  - Windows

(Standard library only)

---

## Installation

Clone or copy the script into your project or utilities folder:

```bash
git clone <your-repo-url>
cd DangerousDave/mac_utilities
```

(Optional) Make executable:

```bash
chmod +x PakMan.py
```

---

## Usage

### Basic interactive upgrade

```bash
python PakMan.py
```

You’ll see:
1. Virtualenv warning (if applicable)
2. Outdated package table
3. Confirmation prompt

---

### Check only (no upgrades)

```bash
python PakMan.py --check-only
```

---

### Auto‑approve upgrades

```bash
python PakMan.py -y
```

---

### Exclude packages

```bash
python PakMan.py --exclude tensorflow torch
```

---

## Example Output

```text
📦 --- PakMan: Python Package Manager ---

🔍 Checking for outdated packages...

📦 Outdated Packages:
Package                   Current         Latest
-------------------------------------------------------
requests                  2.31.0          2.32.3
flask                     2.3.2           3.0.0
-------------------------------------------------------

❓ Upgrade all displayed packages? (y/N):
```

---

## Safety Notes ⚠️

- PakMan **does not uninstall** packages
- Uses the **currently running interpreter**
- Upgrades happen in a **single batch command**
- System Python upgrades are allowed but clearly warned

For system‑critical environments, always prefer:
```bash
python PakMan.py --dry-run
```

---

## Known Limitations

- No per‑package confirmation
- No rollback support
- No dependency conflict resolution
- Assumes `pip` output is valid JSON

---

## How PakMan Fits with Other Tools

| Tool | Purpose |
|----|--------|
| **PakGuy** | Capture environment → `requirements.txt` |
| **PakFriend** | Recover broken installs safely |
| **PakMan** | Upgrade what’s already installed |

Together, they form a **defensive Python environment toolkit**.

---

## Why This Exists

`pip install --upgrade` is powerful—but easy to misuse.

PakMan adds:
- Visibility
- Control
- Intent

Without adding complexity.

---

## License

MIT License

---

## Ideas for Enhancements

Future extensions could include:
- Per‑package confirmation
- Logging to file
- Upgrade retries
- JSON / CSV export
- Integration with `pip-tools`
