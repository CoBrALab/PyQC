# How to generate and resume QC image ratings

This guide shows how to load Quality Control (QC) images into PyQC and record numeric ratings. It also covers image zoom, CSV export, and session resume.

## Prerequisites

- PyQC installed (see [How to install PyQC](install-pyqc.md)).
- QC images in a supported format (`.jpg`, `.jpeg`, `.png`, `.gif`, or `.webp`).
- A numeric rating scale with digits `0` to `9` for each rating column.

> **Note:** Examples below use `pyqc`. If you run PyQC from a local clone, prefix each command with `uv run` (for example, `uv run pyqc --directory ...`).

## 1. Load your QC images

Choose the input method that matches how your images are organized:

- **All images in one directory (sorted alphabetically):**

  ```bash
  pyqc --directory /absolute/path/to/qc_images
  ```

  PyQC scans only the top level of the directory and ignores non-image files. It does not search subdirectories.

- **Specific files or images across subdirectories:**

  ```bash
  pyqc /path/to/qc_images/*/*.png
  ```

  Pass file paths as positional arguments when you need shell globs, a custom file order, or files in multiple directories.

- **Load from the GUI menu:** launch `pyqc` with no arguments, then select **File > Open Directory** or **File > Open Files**.

Do not combine `--directory`, `--csv`, and positional file arguments in one command. PyQC rejects these combinations and exits with an error.

If you need rating columns other than the default `QC_Raw` and `QC_Pre`, configure them before you start rating. See [How to customize rating columns](customize-rating-columns.md).

## 2. Assign ratings with the keyboard

1. Look at the active image in the right pane.
2. Press a digit key from `0` to `9` to record the rating for the active rating column.
3. Press a digit for each remaining rating column on that row.

PyQC fills rating columns from left to right. After you enter a digit in the rightmost rating column, PyQC advances to the next image row. It then moves the insertion cursor back to the first rating column.

Watch the status bar at the bottom right to track progress:

- `12 / 150` shows the current image index and total image count.
- `139 unrated` shows how many rows still have at least one empty rating cell.
- `●` shows that the session has unsaved changes.

![PyQC main window with four rated rows, row 5 active, and the unsaved indicator in the status bar](../images/main-window-rating.png)

## 3. Inspect image details and animations

Animated GIF and animated WebP files play automatically when loaded.

To inspect fine image details:

- Zoom in with `+`, `Ctrl++`, **View > Zoom In**, or scroll up with the mouse wheel.
- Zoom out with `-`, `Ctrl+-`, **View > Zoom Out**, or scroll down with the mouse wheel.
- Display native pixels with `Ctrl+1` (**View > Zoom 1:1**).
- Fit the image to the current pane with `Ctrl+0` (**View > Zoom to Fit**). In fit mode, the image rescales automatically when you resize the window.

Manual zoom levels stay fixed when you resize the window. Zoom resets to the default auto-fit when you move to another image row.

![PyQC window in Zoom 1:1 view with horizontal and vertical scrollbars around the QC image](../images/zoom-1-1.png)

## 4. Skip, jump to, or correct ratings

- **Move without rating:** press `W` or `/` to move up one row. Press `S` or `*` to move down one row. Both reset the insertion cursor to the first rating column.
- **Undo the last rating entry:** press `.` (period). PyQC clears the cell immediately before the insertion cursor and moves the cursor there. If the cursor is on the first rating column, PyQC moves to the previous row and clears its last rating column.
- **Change a specific cell:** click the target rating cell in the left table. PyQC loads that row's image and moves the insertion cursor to the clicked column. Press a digit key `0` to `9` to replace the cell value.
- **Jump to an image from column 0:** click any filename in the `File` column. PyQC loads that image and sets the insertion cursor to the first rating column.

## 5. Save your ratings to CSV

1. Select **File > Save** (or **File > Save As** to choose a new file name).
2. In the file dialog, select the target `.csv` path and click **Save**.

A status message (`Saved <filename>`) shows that the write succeeded and clears the `●` indicator.

If you loaded images with relative paths (for example, `pyqc --directory qc_images`), save the CSV in the same working directory where you ran `pyqc`. If you prefer to move or store the CSV anywhere on disk, pass absolute image paths when you launch PyQC.

If you close PyQC or open another dataset while `●` is visible, PyQC asks whether to save your unsaved ratings.

## 6. Resume an interrupted session

To continue rating from a saved CSV file:

```bash
pyqc --csv /path/to/ratings.csv
```

Or launch PyQC and select **File > Open CSV**.

PyQC restores the saved column headers, file paths, and ratings, then jumps to the first row that contains an empty rating cell. If every row is already rated, PyQC opens the last row.

If column 1 on the resumed row already has a rating, click the empty cell first. When PyQC loads a CSV, the insertion cursor starts in column 1. If you press a digit immediately, PyQC overwrites column 1.

When you finish rating, select **File > Save** to update the loaded CSV file in place.

## Related documentation

- [How to customize rating columns](customize-rating-columns.md)
- [CLI and GUI Controls Reference](../reference/cli-and-controls.md)
- [CSV File Format Reference](../reference/csv-format.md)
