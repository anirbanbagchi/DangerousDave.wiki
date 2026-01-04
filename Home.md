# 🛠️ DangerousDave

Welcome to the **mac_utilities** Wiki 👋  
This repository is a growing collection of **defensive, safety-first Python utilities** designed to make day-to-day developer workflows clearer, safer, and less error-prone.

These tools favor:
- **Visibility before action**
- **Explicit confirmation**
- **Readable output**
- **Minimal dependencies**
- **Script-first automation**

If you like tools that *show you what’s going to happen before it happens*, you’re in the right place.

---

## 📦 Tool Index

### 🐍 Python Environment Management

| Tool | Purpose |
|-----|--------|
| **PakGuy** | Capture your current Python environment into a pinned `requirements.txt` |
| **PakFriend** | Recover broken environments by installing packages one-by-one |
| **PakMan** | Inspect and safely upgrade outdated Python packages |

➡️ Use these together as a **defensive Python package toolkit**.

---

### 🍺 Homebrew & macOS Utilities

| Tool | Purpose |
|-----|--------|
| **BrewMaster** | Safe, prompt-driven Homebrew upgrade assistant |
| **clear_terminal_history** | View and permanently clear Zsh/Bash history files |
| **paths** | Inspect, analyze, and clean up your shell `PATH` |

---

### 💽 System & Disk Utilities

| Tool | Purpose |
|-----|--------|
| **drive_size** | Fast disk usage scanner to find what’s consuming space |
| **all_python** | Detect, switch, and safely remove Python installations |

---

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/mac_utilities.git
   cd mac_utilities
   ```

2. Pick a tool and read its Wiki page:
   - Each script has a **dedicated README** explaining:
     - What it does
     - When to use it
     - Safety considerations
     - Example workflows

3. Run scripts explicitly with Python:
   ```bash
   python <script_name>.py
   ```

---

## 🧠 Design Philosophy

These tools follow a few consistent principles:

### ✅ Safety First
- No destructive defaults
- Confirmation prompts for risky actions
- Clear warnings for global/system operations

### 🔍 Transparency
- Show exactly what will be executed
- Prefer summaries and tables over silent actions
- Logs created where appropriate

### 🧩 Composability
- Each script does **one job well**
- Tools are designed to work together
- No hidden background changes

---

## 📁 Wiki Structure

Each tool has its own page, typically covering:

- Overview
- Features
- Requirements
- Installation
- Usage examples
- Safety notes
- Limitations
- Extension ideas

Use the Wiki sidebar to navigate between tools.

---

## ⚠️ Disclaimer

These scripts are provided **as-is**.

- Review code before running
- Avoid using on production systems without testing
- Use virtual environments when working with Python tooling
- You are responsible for changes made to your system

---

## 🧪 Suggested Workflows

### Rebuilding a Python Environment
1. Run **PakGuy** on the old machine
2. Copy `requirements.txt`
3. Run **PakFriend** on the new machine

### Cleaning a Messy PATH
1. Run **paths.py**
2. Review broken / duplicate entries
3. Use fix mode and apply suggested export

### macOS Maintenance
1. Run **BrewMaster** in dry-run mode
2. Approve upgrades
3. Run **drive_size** to reclaim space

---

## 📜 License

All tools are released under the **MIT License**, unless stated otherwise.

---

## 💡 Contributions & Ideas

This repo is intentionally script-first and opinionated.

Ideas, improvements, and extensions are welcome:
- New utilities
- Safety improvements
- Better reporting
- Cross-platform support

---

Happy hacking — and may your environments stay clean ✨