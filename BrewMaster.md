# 🍺 BrewMaster (`brewmaster.py`)

**BrewMaster** is a safe, user-friendly Homebrew upgrade helper for macOS.  
It improves on `brew upgrade` by giving you **clear visibility**, **confirmation prompts**, and **dry‑run support**, so you always know *what* will be upgraded *before* anything changes.

This tool is ideal if you want:
- A cleaner upgrade experience than raw `brew` commands
- Guardrails before upgrading dozens of formulae or casks
- A scriptable, repeatable Homebrew maintenance workflow

---

## Features

### 🔍 Smart Outdated Detection
- Detects **outdated formulae**
- Detects **outdated casks**
- Supports **`--greedy` casks** (auto-updating apps like Chrome, Zoom, etc.)
- Clean summary output before any upgrade runs

### 🛡️ Safety First
- Explicit **confirmation prompt** before upgrades
- `--check-only` mode (no upgrades performed)
- `--dry-run` mode to preview *exact commands* without executing them

### ⚡ Flexible Execution
- Upgrade formulae and casks separately
- Stream live output from Homebrew
- ANSI-colored output for readability
- Automatic cleanup (`brew cleanup`) at the end

---

## Requirements

- macOS
- Homebrew installed  
  👉 https://brew.sh
- Python **3.9+** recommended (uses modern typing)

---

## Installation

Clone or copy the script into a directory of your choice:

```bash
git clone <your-repo-url>
cd DangerousDave/mac_utilities
```

Make it executable:

```bash
chmod +x brewmaster.py
```

---

## Usage

Run directly:

```bash
./brewmaster.py
```

Or via Python:

```bash
python3 brewmaster.py
```

---

## Command-Line Options

| Flag | Description |
|-----|------------|
| `-y`, `--yes` | Auto-approve all upgrades (no prompt) |
| `--check-only` | Show outdated packages but **do not upgrade** |
| `--dry-run` | Print commands without executing them |
| `--greedy` | Include auto-updating casks (**default**) |
| `--no-greedy` | Exclude greedy casks |

---

## Example Workflows

### 1️⃣ Check what’s outdated (no upgrades)

```bash
./brewmaster.py --check-only
```

### 2️⃣ Preview upgrades safely

```bash
./brewmaster.py --dry-run
```

### 3️⃣ Fully automated upgrade

```bash
./brewmaster.py -y
```

### 4️⃣ Exclude greedy casks

```bash
./brewmaster.py --no-greedy
```

---

## What BrewMaster Actually Runs

Under the hood, BrewMaster orchestrates:

```bash
brew update
brew outdated --formula
brew outdated --cask [--greedy]
brew upgrade <formulae>
brew upgrade --cask [--greedy] <casks>
brew cleanup
```

…but only **after** showing you a summary and asking for confirmation (unless `-y` is used).

---

## Output Preview

```text
🍺 --- BrewMaster ---

🔍 Checking outdated formulae...
🔍 Checking outdated casks...

📦 Summary:
3 outdated formulae:
  • python
  • node
  • git

2 outdated casks (greedy):
  • google-chrome
  • zoom

❓ Upgrade these packages? (y/N):
```

---

## Safety Notes

- BrewMaster **does not** uninstall anything
- No filesystem deletion beyond what Homebrew itself performs
- Dry-run mode is strongly recommended for first use

---

## Known Limitations

- macOS only (Homebrew-specific)
- Assumes `brew` is available on PATH
- Does not manage taps or pinned packages (by design)

---

## Why This Exists

Homebrew is powerful—but sometimes *too* easy to run blindly.

BrewMaster exists to:
- Reduce upgrade surprises
- Add human-friendly confirmations
- Provide a reusable maintenance script for engineers

---

## License

MIT License