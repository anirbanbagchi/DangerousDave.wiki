# 💽 Drive Size Explorer

`drive_size.py` is a fast, single-pass **disk usage analysis tool** that scans a drive or directory and reports the **largest files and folders by cumulative size**.

It’s designed to answer one simple question quickly:

> **“What’s taking up space on this drive?”**

This script works especially well on **large directory trees** where traditional tools feel slow or noisy.

---

## Features

### 📊 Accurate Size Calculation
- Walks the directory tree **once**
- Aggregates file sizes into **cumulative folder sizes**
- Avoids double-counting by:
  - Skipping symlinks
  - Tracking already-visited real paths

### 🚀 Efficient & Safe
- Uses `os.walk()` with guardrails
- Skips inaccessible or transient files gracefully
- No deletion, no modification — **read-only analysis**

### 📋 Clean, Sorted Output
- Displays results sorted by **largest size first**
- Human-readable sizes:
  - KiB
  - MiB
  - GiB
- Configurable output limit (default: top 50)

---

## Requirements

- Python **3.x**
- Standard library only (no external dependencies)
- Works on:
  - Windows
  - macOS
  - Linux

---

## Installation

Clone or copy the script into a local directory:

```bash
git clone <your-repo-url>
cd DangerousDave/mac_utilities
```

(Optional) Make executable:

```bash
chmod +x drive_size.py
```

---

## Usage

### Scan the default root

```bash
python drive_size.py
```

> Default root is `/`  
> On Windows, you’ll usually want to specify a drive explicitly.

---

### Scan a specific directory or drive

```bash
python drive_size.py C:\\
```

```bash
python drive_size.py /Users/anirban
```

---

## Example Output

```text
[+] Scanning C:\ …
[✓] Scan finished.

  112.43 GiB   C:\Users\anirban
   38.71 GiB   C:\Program Files
   19.02 GiB   C:\Windows
    7.83 GiB   C:\ProgramData
```

---

## How It Works (Internals)

1. Walks the directory tree using `os.walk`
2. Records **file sizes per folder**
3. Propagates sizes upward so parent folders include children
4. Sorts everything by total size (descending)
5. Prints the top N results

This approach is **much faster** than repeatedly recalculating folder sizes.

---

## Configuration

Inside the script:

```python
print_report(sizes_dict.items(), limit=50)
```

You can:
- Increase the limit
- Remove the limit entirely
- Pipe output to a file for further analysis

---

## Safety Notes ⚠️

- Some folders may be skipped due to permissions
- Size results reflect what Python can access
- Large drives can still take time — expect minutes on very large disks

---

## Known Limitations

- No live progress bar
- No exclusion filters (yet)
- No JSON / CSV export (easy to add)

---

## Why This Exists

GUI disk analyzers are great — until you need:
- A **scriptable**
- **SSH-friendly**
- **dependency-free**
solution

This tool gives you a fast, transparent view of disk usage using nothing but Python.

---

## License

MIT License

---

## Ideas for Enhancements

If you want to extend this script:
- Add file-type grouping (`.log`, `.zip`, `.mp4`, etc.)
- Add JSON / CSV output
- Add ignore patterns (`.git`, `node_modules`)
- Add parallel scanning for network drives
