# CLI and GUI Controls Reference

This page describes the command-line interface, supported image formats, menu actions, keyboard shortcuts, mouse controls, and status bar indicators in PyQC `0.1.0`.

For task procedures, see [How to install PyQC](../how-to/install-pyqc.md), [How to generate and resume QC image ratings](../how-to/rate-qc-images.md), and [How to customize rating columns](../how-to/customize-rating-columns.md).

## Command-line interface

### Syntax

```text
pyqc [-h] [-d DIRECTORY] [-c CSV] [--blind-filenames] [--version] [files ...]
```

When you run PyQC from a local clone with `uv`, prefix the command with `uv run`:

```text
uv run pyqc [-h] [-d DIRECTORY] [-c CSV] [--blind-filenames] [--version] [files ...]
```

If you pass no arguments, PyQC opens an empty window with the default columns (`File`, `QC_Raw`, `QC_Pre`).

### Positional arguments

| Argument | Type | Required | Default | Behavior |
| --- | --- | --- | --- | --- |
| `files` | One or more file paths | No | Empty list | Loads the listed file paths in the exact order given. Does not filter by file extension. |

### Options

| Option | Short form | Value | Default | Behavior |
| --- | --- | --- | --- | --- |
| `--help` | `-h` | None | N/A | Prints CLI usage, options, keyboard shortcut summary, and examples, then exits with code `0`. |
| `--directory` | `-d` | `DIRECTORY` | `None` | Loads all supported regular image files in the top level of `DIRECTORY`, sorted alphabetically by path. Does not search subdirectories. |
| `--csv` | `-c` | `CSV` | `None` | Loads column headers, file paths, and ratings from `CSV`. Jumps to the first row with an empty rating cell, or the last row if all cells contain ratings. |
| `--blind-filenames` | None | None | Off | Replaces filenames with row labels (`Image 1`, `Image 2`, …) in the ratings table and image load errors. |
| `--version` | None | None | N/A | Prints `PyQC 0.1.0` and exits with code `0`. |

### Input constraints and exit behavior

- You must provide at most one input source (`files`, `--directory`, or `--csv`).
- If you combine any two of `files`, `--directory`, and `--csv`, PyQC prints an error message to standard error and exits with code `2`:
  - `Cannot specify both --directory and --csv`
  - `Cannot specify both --directory and file arguments`
  - `Cannot specify both --csv and file arguments`
- If `--directory` contains no supported images, PyQC prints `Warning: No image files found.` to standard output and opens with no files loaded.
- If `--directory` or `--csv` points to a path that does not exist, Python raises `FileNotFoundError` and exits with a non-zero status.
- If you press `Ctrl+C` in the terminal that started PyQC, the application exits cleanly (PyQC polls `SIGINT` every 200 ms via a `QTimer`).

### Minimal CLI examples

```bash
pyqc image1.jpg image2.png
pyqc --directory /path/to/images
pyqc --csv /path/to/ratings.csv
pyqc --blind-filenames --csv /path/to/ratings.csv
```

Use `--blind-filenames` on each run, including when resuming a CSV. It applies to all files opened during the session and preserves their order. File pickers and saved CSVs still show real paths. Check the images and column names for identifying information before sharing them with a rater.

## Supported image formats

The `--directory` flag, **File > Open Directory**, and **File > Open Files** filter for these extensions (case-insensitive):

| Extension | Playback mode | Notes |
| --- | --- | --- |
| `.jpg`, `.jpeg` | Static image (`QPixmap`) | Smooth scaling that keeps aspect ratio. |
| `.png` | Static image (`QPixmap`) | Smooth scaling that keeps aspect ratio. |
| `.gif` | Static (`QPixmap`) or animated (`QMovie`) | Multi-frame files (`imageCount() > 1`) animate automatically. |
| `.webp` | Static (`QPixmap`) or animated (`QMovie`) | Multi-frame files animate automatically when supported by Qt. |

Positional `files` arguments and CSV rows pass paths directly to Qt `QImageReader` without an extension filter. If Qt cannot read an image file, the image pane displays:

```text
Failed to load: <path>
<Qt error message>
```

## Window layout

The main window contains three regions:

| Region | Component | Details |
| --- | --- | --- |
| Left pane | Ratings table (`QTableWidget`) | Column 0 (`File`) shows each filename without its directory or extension. Columns `1..N` store ratings (default: `QC_Raw`, `QC_Pre`). Table focus is disabled so keyboard shortcuts stay active. |
| Right pane | Scrollable image view (`QScrollArea` + `SaneDefaultsImageLabel`) | Displays `Load Images for QC` before files load. A draggable horizontal splitter separates the table and image panes. |
| Bottom bar | Status bar (`QStatusBar`) | Displays permanent progress and unsaved-change indicators on the right, and temporary save notifications on the left. |

## Menu bar actions

### File menu

| Menu item | Shortcut | Behavior |
| --- | --- | --- |
| **Save** | None | Writes ratings to the current CSV path. Opens **Save As** if no CSV path is set. |
| **Save As** | None | Opens a file dialog (`CSV(*.csv)`), sets the active CSV path, and writes the CSV file. |
| **Open Files** | None | Opens a multi-file picker for supported images. Prompts to save unsaved changes first. Resets columns to defaults and clears the active CSV path. |
| **Open Directory** | None | Opens a directory picker and loads supported top-level images sorted by path. Prompts to save unsaved changes first. Resets columns to defaults and clears the active CSV path. |
| **Open CSV** | None | Opens a file picker (`CSV(*.csv)`) and loads a saved CSV file. Prompts to save unsaved changes first. |
| **Quit** | None | Closes the main window. Prompts to save unsaved changes first. |

When unsaved changes exist, **Open Files**, **Open Directory**, **Open CSV**, **Quit**, and the window close button display an **Unsaved Changes** dialog (`Yes`, `No`, `Cancel`, default `Cancel`).

### View menu

| Menu item | Shortcut | Behavior |
| --- | --- | --- |
| **Zoom 1:1** | `Ctrl+1` | Displays the image at native pixel size (`scaleFactor = 1.0`). Disables fit mode. |
| **Zoom to Fit** | `Ctrl+0` | Scales the image to fit the viewport and keeps aspect ratio. Enables fit mode so the image rescales when the window resizes. |
| **Zoom In** | `Ctrl++` | Multiplies the current zoom scale by `1.1` (10% increase). Disables fit mode. |
| **Zoom Out** | `Ctrl+-` | Multiplies the current zoom scale by `0.9` (10% decrease). Disables fit mode. |

### Columns menu

| Menu item | Shortcut | Behavior |
| --- | --- | --- |
| **Add Column** | None | Opens an input dialog (default `QC_New`) and appends a rating column with empty cells. Rejects duplicate names with a **Duplicate Column** warning and ignores empty or whitespace-only input. |
| **Rename Column** | None | Renames the currently selected rating column (`currentColumn()`). No action if column 0 (`File`) is selected or no column is selected. |
| **Remove Column** | None | Prompts with **Confirm Remove** (`Yes` or `No`, default `No`) and deletes the currently selected rating column and its data. No action on column 0 (`File`). |

### Column header context menu

If you right-click any rating column header (column index `>= 1`), PyQC opens a context menu with three actions:

- **Add Column** — appends a new rating column at the right end of the table.
- **Rename Column** — renames the right-clicked column regardless of which cell is selected.
- **Remove Column** — prompts for confirmation and removes the right-clicked column regardless of which cell is selected.

Column 0 (`File`) is locked. If you right-click the `File` header, the menu displays no actions.

## Keyboard shortcuts and mouse controls

| Input | Action | Operational rules |
| --- | --- | --- |
| `0`–`9` | Assign rating | Writes the digit to the active row and insertion column, marks the session unsaved (`●`), and moves the insertion column one step right. After the last rating column, wraps to column 1 and advances to the next row (except on the final row). No action if zero rating columns exist. |
| `.` (period) | Undo last rating cell | If the insertion column is past column 1, clears the cell to its left on the current row and moves the insertion column left. If on column 1 and past row 1, moves up one row and clears the last rating column of that row. No action at row 1, column 1. |
| `W` or `/` | Previous image | Moves up one row and keeps all ratings unchanged. Resets the insertion column to column 1 and resets zoom. |
| `S` or `*` | Next image | Moves down one row and keeps all ratings unchanged. Resets the insertion column to column 1 and resets zoom. |
| `+` or `Ctrl++` | Zoom in | Multiplies current zoom scale by `1.1` and preserves center scroll position. On keyboards without a numpad, `+` may require `Shift+=`. |
| `-` or `Ctrl+-` | Zoom out | Multiplies current zoom scale by `0.9` and preserves center scroll position. |
| `Ctrl+1` | Zoom 1:1 | Displays native pixel dimensions (`1.0` scale). |
| `Ctrl+0` | Zoom to Fit | Scales image to fit the viewport and rescales on window resize. |
| Mouse wheel up / down | Zoom in / out | Multiplies zoom scale by `1.1` (scroll up) or `0.9` (scroll down). |
| Left-click rating cell | Jump to row and column | Loads the clicked row's image and sets the insertion column to the clicked rating column. Resets zoom. |
| Left-click `File` cell | Jump to row | Loads the clicked row's image and sets the insertion column to column 1. Resets zoom. |

When you move to a different row, zoom resets to default auto-fit (`widgetResizable = True`, `scaleFactor = None`, fit mode off). Manual zoom levels stay fixed when the window resizes.

## Status bar indicators

| Text | Location | Condition |
| --- | --- | --- |
| `No files loaded` | Permanent (right) | No image files are currently loaded. |
| `<row> / <total>` | Permanent (right) | 1-based index of the active image and total loaded images (for example, `3 / 25`). |
| `<N> unrated` | Permanent (right) | Appended when `N >= 1` rows have at least one empty rating cell. Omitted when every rating cell in every row is filled. |
| `●` | Permanent (right) | Appended when unsaved ratings or column changes exist. Cleared when you save or load a new dataset. |
| `Saved <filename>` | Temporary (left) | Shown for 3 seconds after a CSV write succeeds. Reads `Saved ratings` with `--blind-filenames`. |

## Related documentation

- [CSV File Format Reference](csv-format.md)
- [How to generate and resume QC image ratings](../how-to/rate-qc-images.md)
- [How to customize rating columns](../how-to/customize-rating-columns.md)
