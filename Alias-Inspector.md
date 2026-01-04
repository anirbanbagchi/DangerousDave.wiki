# 🧠 Alias Inspector

**AliasInspector** is cross-shell utility for discovering, normalizing, and tracing **user-defined shell aliases** across `zsh` and `bash`.

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Output Format](#output-format)
- [Startup Files Scanned](#startup-files-scanned)
- [Internal Architecture](#internal-architecture)
- [Limitations](#limitations)
- [Use Cases](#use-cases)
- [Future Enhancements](#future-enhancements)

---

## Overview

**Alias Inspector** is a Python-based inspection tool that goes beyond the standard `alias` command by answering a critical question:

> **Where is this alias actually defined?**

The tool:
- Loads aliases exactly as your shell does
- Traverses sourced configuration files
- Scans Oh My Zsh plugins and custom scripts
- Produces a clean, colorized, terminal-friendly report

This makes it ideal for debugging shell environments, auditing configurations, and cleaning up legacy setups.

---

## Features

- Supports **zsh** and **bash**
- Executes shells in **interactive mode** to load aliases correctly
- Normalizes alias output between shells
- Tracks alias **definition file and line number**
- Recursively follows `source` and `.` directives
- Scans **Oh My Zsh** plugins and custom scripts
- Terminal-width–aware table layout
- Clear visual status indicators

---

## How It Works

1. **Shell Invocation**
   - Runs:
     ```bash
     zsh -i -c alias
     bash -i -c alias
     ```
   - Ensures aliases are loaded exactly as in a real shell session

2. **Alias Normalization**
   - Handles both formats:
     ```bash
     alias ll='ls -lah'     # bash
     ll='ls -lah'           # zsh
     ```

3. **Source Discovery**
   - Scans startup files
   - Follows `source` / `.` includes recursively
   - Limits recursion depth to prevent infinite loops

4. **Definition Indexing**
   - Builds a map:
     ```
     alias_name → file + line number
     ```

5. **Formatted Output**
   - Displays a colorized table
   - Highlights aliases without a discoverable source

---

## Usage

### Run directly
```bash
python3 all_aliases.py
```

### Or make executable
```bash
chmod +x all_aliases.py
./all_aliases.py
```

---

## Output Format

```
⎇  ZSH ALIASES
------------------------------------
STAT   ALIAS              DEFINITION                     SOURCE
✔      ll                 ll='ls -lah'                  ~/.zshrc:42
✖      gst                gst='git status'              <not found>
```

### Legend
- **✔** Source file found
- **✖** Source file not found

---

## Startup Files Scanned

### Zsh
- `~/.zshrc`
- `~/.zprofile`
- `~/.zshenv`
- `~/.zlogin`
- `/etc/zshrc`
- `/etc/zprofile`
- Oh My Zsh:
  - `~/.oh-my-zsh/custom/**/*.zsh`
  - `~/.oh-my-zsh/plugins/**/*.plugin.zsh`

### Bash
- `~/.bashrc`
- `~/.bash_profile`
- `~/.bash_login`
- `~/.profile`
- `/etc/bashrc`
- `/etc/profile`

---

## Internal Architecture

### ANSI Formatting (`class C`)
Centralized ANSI color and style definitions used throughout output rendering.

---

### `get_aliases(shell_name)`
- Runs the shell interactively
- Captures and normalizes alias output
- Returns a dictionary of alias definitions

---

### `print_aliases(shell_name, aliases)`
- Dynamically calculates column widths
- Wraps long definitions
- Displays multi-source aliases cleanly
- Adapts to terminal width

---

### `_build_definition_index(shell_name)`
- Determines which startup files to scan
- Includes Oh My Zsh paths for `zsh`
- Returns indexed alias locations

---

### `_discover_sourced_files()`
- Recursively follows `source` and `.` directives
- Depth-limited for safety
- Prevents duplicate scans

---

### `_index_alias_definitions()`
- Regex-based alias detection:
  ```bash
  alias name=...
  ```
- Tracks file, line number, and content

---

## Limitations

- Does not evaluate shell conditionals or runtime logic
- Detects `alias` statements only (not shell functions)
- Cannot trace dynamically generated aliases
- Assumes standard shell startup behavior

---

## Use Cases

- Debugging unexpected alias overrides
- Auditing inherited aliases from plugins
- Cleaning up bloated shell configs
- Understanding complex shell environments
- Verifying alias origins on shared machines

---

## Future Enhancements

- Export to JSON / CSV
- Detect alias overrides and shadowing
- Include shell functions
- CLI flags (`--shell`, `--json`, `--no-color`)
- Interactive TUI mode

---

## License

MIT License