# 🧭 PATH Inspector

`paths.py` is a **PATH analysis + cleanup assistant** for macOS/Linux that helps you understand (and safely fix) your shell `PATH`.

It provides:
- A readable report of your `PATH` entries
- Categorization into developer/toolchain buckets
- Detection of **broken**, **duplicate**, and **shadowed** entries
- An interactive **fix mode** that suggests replacements and logs every action

> If you’ve ever wondered why `python`, `node`, `java`, `kubectl`, or `brew` “isn’t the one you expected,” PATH Inspector is built for exactly that.

---

## Features

### 🔍 Deep PATH Analysis
- Parses current `PATH` from environment
- Expands:
  - `~`
  - environment variables
- Normalizes paths (resolves symlinks when possible)
- Detects:
  - **Broken/missing directories**
  - **Duplicate PATH entries**
  - **Shadowed entries (heuristic)**
    - When an earlier entry is an ancestor of a later entry, making the later one redundant-ish

### 🧠 Smart Categorization
Classifies entries using heuristic rules:

- **System**
- **Apple / Xcode / Developer**
- **Homebrew**
- **Python**
- **Node.js**
- **Java**
- **Go**
- **Rust**
- **Ruby**
- **Android**
- **Cloud / DevOps**
- **Databricks**
- **Databases**
- **Dotfiles / User Local**
- **Other / Unknown**

### ✨ Rich UI (Optional)
If [`rich`](https://github.com/Textualize/rich) is installed:
- Pretty tables
- Grouped category tree
- Highlighting:
  - **Red** → broken
  - **Yellow** → duplicates
  - **Magenta** → shadowed

If `rich` is not installed, it falls back to clean text output.

### 🛠 Interactive Fix Mode (`--fix`)
When broken entries exist, PATH Inspector can enter an interactive fixer that lets you:

- Keep an entry
- Remove it from PATH
- Replace it with a manual path
- Replace it with a suggested alternative
- Create the directory (`mkdir -p`) and keep it

Every action is logged to a timestamped file:

```text
path_fix_log_YYYYMMDD_HHMMSS.log
```

> Fix mode does **not** automatically update your shell profile. It prints an `export PATH="..."` line you can apply or paste into your profile.

### 🧾 JSON Output (`--json`)
Outputs a structured JSON summary including:
- Raw PATH string
- Entry details
- Flags
- Summary counts
- Log file location (if fix mode was used)

---

## Requirements

- macOS or Linux (PATH handling is POSIX-oriented)
- Python **3.8+**
- Optional: `rich` (for nicer output)

Install rich:

```bash
python3 -m pip install rich
```

---

## Installation

Clone or copy the script:

```bash
git clone <your-repo-url>
cd DangerousDave/mac_utilities
```

(Optional) make executable:

```bash
chmod +x paths.py
```

---

## Usage

### Basic report

```bash
python3 paths.py
```

### JSON output

```bash
python3 paths.py --json
```

### Interactive fix mode

```bash
python3 paths.py --fix
```

If you don’t pass `--fix`, the script will still ask:

```text
Found 3 broken PATH entries. Fix them now? [y/N]:
```

---

## Example Output (Rich Mode)

**Ordered PATH Entries** shows every entry in order with flags like:

- `BROKEN` — directory missing/not a folder  
- `DUP(03)` — duplicate of entry #03  
- `SHADOW(01)` — shadowed by earlier entry #01  

Example:

```text
#  Path                         Category      Flags
01 /opt/homebrew/bin            Homebrew      -
02 /usr/bin                     System        -
03 /Users/me/.local/bin         Dotfiles      -
04 /Users/me/.local/bin         Dotfiles      DUP(03)
05 /Users/me/old/tool/bin       Other         BROKEN
```

---

## How Fix Mode Works

Fix mode edits a **temporary PATH list** in-memory, and repeatedly re-analyzes it after each change.

At the end, it prints a ready-to-copy command:

```bash
export PATH="...:...:..."
```

To persist permanently, paste that export line into:
- `~/.zshrc` (most macOS users)
- `~/.bash_profile` or `~/.bashrc` (bash users)

---

## Logs

A log is always created beside the script:

```text
path_fix_log_YYYYMMDD_HHMMSS.log
```

Log contains:
- Original PATH
- Every fix action (remove/replace/mkdir)
- Final proposed PATH

---

## Safety Notes ⚠️

- PATH Inspector **does not automatically modify** your shell config
- Fix mode only changes the PATH in memory and prints a suggested export line
- Directory creation (`mkdir -p`) happens only when you explicitly choose it

---

## Known Limitations

- Heuristic classification (best-effort; not perfect)
- Shadow detection is heuristic and may flag rare cases that aren’t truly redundant
- Not designed for Windows PATH formats

---

## License

MIT License

---

## Ideas for Enhancements

- Add `--apply` option to write directly to `~/.zshrc` (with backup)
- Support Fish shell (`config.fish`)
- Add exclusion patterns (ignore specific folders)
- Add non-interactive mode for CI audits
