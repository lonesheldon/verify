# verify

```
  ██╗   ██╗███████╗██████╗ ██╗███████╗██╗   ██╗
  ██║   ██║██╔════╝██╔══██╗██║██╔════╝╚██╗ ██╔╝
  ██║   ██║█████╗  ██████╔╝██║█████╗   ╚████╔╝ 
  ╚██╗ ██╔╝██╔══╝  ██╔══██╗██║██╔══╝    ╚██╔╝  
   ╚████╔╝ ███████╗██║  ██║██║██║        ██║   
    ╚═══╝  ╚══════╝╚═╝  ╚═╝╚═╝╚═╝        ╚═╝   
```

**File integrity, step by step.** A terminal menu tool that walks you through checking that a file, a copy, a folder or a drive cable is intact.

## What it does

| # | Mode | Purpose |
|---|------|---------|
| 1 | Check a file | Read a file, hash it, and match the result against a source hash |
| 2 | Compare two files | Original vs copy |
| 3 | Folder hash list | Make a hash list for a folder, or check a folder against an existing list |
| 4 | Cable check | Read the SATA CRC error counter to spot a bad cable |

## Install

```bash
git clone https://github.com/lonesheldon/verify.git
cd verify
sudo install -m 755 verify /usr/local/bin/verify
```

No sudo? Install to your home folder instead:

```bash
mkdir -p ~/.local/bin
install -m 755 verify ~/.local/bin/verify
```

Make sure `~/.local/bin` is in your `PATH`.

## Usage

```bash
verify
```

Pick a mode with the arrow keys and press Enter.

| Key | Action |
|-----|--------|
| ↑ ↓ | Move |
| Enter | Select |
| ← | Back |
| q | Quit |

## Notes

- The cable check reads drive health data, which usually needs root. If it reports no access, run `sudo verify`.
- A matching hash means the file is identical to the source. A mismatch means the file changed or was damaged in transit or storage. Re-copy it and check again, and run the cable check if mismatches keep happening.

## Requirements

Interpreter: `#!/bin/bash` (see the top of the `verify` file for the exact shebang).
