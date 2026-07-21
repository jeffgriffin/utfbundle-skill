---
name: utfbundle
description: Pack a directory of text (and mixed binary) files into a single self-extracting Python script, or unpack such a bundle back into an identical directory tree. Use whenever the user wants to share, paste, upload, or hand off a whole project/directory as ONE file — "bundle this project", "pack this into one file", "turn this into a single script I can paste", or any workflow that only accepts one text attachment/paste. Also use to unpack/extract a "*_bundle.py" file. Prefer over zip/tar when the destination is plain-text-only (chat box, text field) or reversibility without compression/encryption is wanted. Not for cases needing compression or encryption — use tar/zip instead.
---

# utfbundle

Entry point: `scripts/utfbundle.py` (symlink into vendored submodule; already synced).

Check flags via `--help` rather than guessing — cheap, authoritative:
```bash
python3 <skill_dir>/scripts/utfbundle.py --help
```

## Pack

```bash
cd /path/to/project && python3 <skill_dir>/scripts/utfbundle.py            # -> ./<dirname>_bundle.py, extracts to . by default
python3 <skill_dir>/scripts/utfbundle.py path/to/project -o out.py         # named dir -> extracts to subdir named after it
python3 <skill_dir>/scripts/utfbundle.py path/to/project -p '!*.log' -p '!secrets.*'   # ad-hoc excludes
```

Default excludes (no `.bundlespec`): `.git/ __pycache__/ *.pyc target/ node_modules/ .DS_Store *_bundle.py`.

**Before packing:** scan for secrets/.env/credentials — no secret-scanning happens automatically. Add a `.bundlespec` exclude or flag to the user if found.

## `.bundlespec` (inverted gitignore syntax)

Bare line = include, `!` line = exclude. Last match wins, top to bottom.
```
src/**
assets/**
!target/
!*.log
```

## Unpack

```bash
python3 some_project_bundle.py [dest]   # self-contained, no skill script needed
```

