# Localization Post-Processing Notebook

A Jupyter notebook for cleaning up and validating localization job deliverables before final delivery.

## Overview

The notebook automates six post-processing tasks on a tree of `localization-job-*` folders:

1. **Fix `xml:lang` casing** — normalizes all `xml:lang` attribute values to lowercase.
2. **Rename language folders** — replaces underscores with hyphens in language-code folder names (e.g. `sv_SE` → `sv-SE`).
3. **Lift `releases` folder** — moves a nested `releases` directory up to the correct level and removes empty intermediate folders.
4. **Compare structure** — diffs each language folder against the `source-language-reference` to find missing or extra files.
5. **Sync missing files** — copies anything missing in a language folder from `source-language-reference`, then re-runs the comparison to confirm.
6. **Archive jobs** — zips each `localization-job-*` folder individually, ready for delivery.

## Requirements

- Python 3.8+
- No third-party dependencies — uses only the standard library (`os`, `re`, `shutil`, `zipfile`).

## Configuration

All paths are set in **Cell 1** (the only cell you need to edit):

| Variable | Description |
|---|---|
| `folder_path` | Local folder used by Cells 2–4 (xml:lang fix, rename, releases lift) |
| `done_root` | Root of the completed/translated job tree |
| `source_root` | Root of the source job tree (contains `source-language-reference`) |

## Usage

Run cells **top to bottom**:

| Cell | Task |
|---|---|
| 1 | Imports, path config, shared helpers |
| 2 | Fix `xml:lang` casing in `folder_path` |
| 3 | Rename `_` → `-` in language folder names |
| 4 | Lift `releases` to the correct directory level |
| 5 | Compare done vs source structure (dry run) |
| 6 | Copy missing files + post-sync verification |
| 7 | Zip each job folder |

> Cells 2–4 operate on `folder_path` (local/test).  
> Cells 5–7 operate on `done_root` / `source_root` (full job tree).

## Expected Folder Structure

```
source_root/
└── localization-job-1234/
    └── source-language-reference/   ← reference structure
        ├── file_a.xml
        └── releases/
            └── ...

done_root/
└── localization-job-1234/
    ├── sv-SE/                        ← language folder
    │   ├── file_a.xml
    │   └── releases/
    └── da-DK/
        └── ...
```

## What Was Optimized

Compared to the original notebook:

- **Single path configuration block** — `done_root`, `source_root`, `folder_path`, and all imports are defined once in Cell 1. Previously, paths and imports were repeated across multiple cells.
- **Shared helper functions** — `list_files_recursive()` and `iter_job_folders()` are defined once and reused everywhere. Previously `list_files_recursive` was defined in one cell and silently relied upon in the next.
- **No duplicated comparison loop** — the sync cell reuses `compare_job()` for post-sync verification instead of copy-pasting the entire loop.
- **`iter_job_folders()` helper** — replaces three identical `sorted(d for d in os.listdir(...) if d.startswith(...))` expressions.
