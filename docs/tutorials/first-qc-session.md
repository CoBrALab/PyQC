# Rate your first batch of QC images

In this tutorial, we will install PyQC, create three sample PNG images, and rate them across two default quality columns. We will also undo a rating, zoom an image, resume from a CSV file, and inspect the output.

## Prerequisites

Before you start, make sure you have these items on your machine:

- A desktop display (Linux, macOS, or Windows) that can open GUI windows.
- `git` on your `PATH`.
- `uv` on your `PATH`. If you do not have `uv`, see [How to install PyQC](../how-to/install-pyqc.md).

## 1. Clone the repository and install dependencies

First, clone the PyQC repository and enter its directory:

```bash
git clone https://github.com/CoBrALab/PyQC.git
cd PyQC
```

Next, install the Python dependencies with `uv`:

```bash
uv sync
```

Now check that the `pyqc` command runs:

```bash
uv run pyqc --version
```

The command prints:

```text
PyQC 0.1.0
```

## 2. Create three practice QC images

We will create three solid-color PNG images in a practice directory so we have safe sample data to rate. Run this command from the `PyQC` directory:

```bash
uv run python -c '
from pathlib import Path
from PyQt5.QtGui import QColor, QImage

out = Path.home() / "pyqc-practice"
out.mkdir(exist_ok=True)
samples = [
    ("subj01_qc.png", "#2b5b84"),
    ("subj02_qc.png", "#3b8c66"),
    ("subj03_qc.png", "#b84a39"),
]
for name, color in samples:
    img = QImage(640, 480, QImage.Format_RGB32)
    img.fill(QColor(color))
    img.save(str(out / name))
print(f"Created {len(samples)} sample images in {out}")
'
```

The command prints output similar to:

```text
Created 3 sample images in /home/<user>/pyqc-practice
```

## 3. Open the practice directory in PyQC

Now launch PyQC and pass the practice directory with `--directory`:

```bash
uv run pyqc --directory ~/pyqc-practice
```

The PyQC window opens. Notice these three parts of the window:

- The table on the left lists `subj01_qc`, `subj02_qc`, and `subj03_qc` under the `File` column. PyQC strips directory paths and file extensions in the table display.
- Two empty rating columns appear next to `File`: `QC_Raw` and `QC_Pre`.
- The right pane displays the first image (`subj01_qc`, blue).
- The status bar at the bottom right shows `1 / 3   3 unrated`.

![PyQC window after step 3 with three unrated practice images and the blue subj01_qc image active](../images/tutorial-initial.png)

If the window does not appear on Linux, check that your terminal session has an active desktop display (`DISPLAY` or `WAYLAND_DISPLAY`).

## 4. Rate the first image

We assign single-digit ratings from `0` to `9` directly from the keyboard.

First, press `4` on your keyboard.

Check the table and status bar:

- PyQC writes `4` into the `QC_Raw` cell for `subj01_qc`.
- The status bar now shows `1 / 3   3 unrated   ●`. The `●` dot shows that you have unsaved changes, and `subj01_qc` still counts as unrated because `QC_Pre` is empty.

Next, press `3` on your keyboard.

Notice what happens immediately:

- PyQC writes `3` into the `QC_Pre` cell for `subj01_qc`.
- Because `QC_Pre` is the last rating column, PyQC automatically advances to row 2 (`subj02_qc`, green).
- The status bar updates to `2 / 3   2 unrated   ●`.

## 5. Undo a mistake and inspect image zoom

Now we will fix a wrong keypress and inspect image detail.

First, press `2` to enter a rating in `QC_Raw` for `subj02_qc`.

Next, press `.` (period) to undo that entry.

Notice that the `QC_Raw` cell for `subj02_qc` becomes empty again, and PyQC stays on row 2.

Now inspect the image at full pixel resolution:

1. Press `Ctrl+1` (or select **View > Zoom 1:1**). The image displays at its native 640 × 480 pixel size.
2. Press `Ctrl+0` (or select **View > Zoom to Fit**). The image scales back to fit the right pane.

Now rate `subj02_qc` properly: press `5`, then press `4`.

Check that PyQC advances to row 3 (`subj03_qc`, red) and the status bar shows `3 / 3   1 unrated   ●`.

## 6. Save your partial session and close PyQC

We will save our work before we finish row 3. That lets us resume the session from a CSV file.

1. Select **File > Save** in the menu bar.
2. In the file dialog, navigate to `~/pyqc-practice`.
3. Enter `practice_ratings.csv` as the file name and click **Save**.

Notice two signals that the save succeeded:

- A temporary message `Saved practice_ratings.csv` appears in the status bar.
- The `●` dot disappears, and the status bar reads `3 / 3   1 unrated`.

Now select **File > Quit** to close PyQC.

## 7. Resume from the CSV file and finish rating

Launch PyQC again and pass the saved file with `--csv`:

```bash
uv run pyqc --csv ~/pyqc-practice/practice_ratings.csv
```

The terminal prints:

```text
Opening CSV file: /home/<user>/pyqc-practice/practice_ratings.csv
```

Notice that PyQC loads your previous ratings for `subj01_qc` and `subj02_qc`. It opens row 3 (`subj03_qc`) because row 3 is the first row with an empty rating cell. The status bar shows `3 / 3   1 unrated`.

![PyQC window after CSV resume with rows 1 and 2 rated and the red subj03_qc image active](../images/tutorial-resumed.png)

Now rate `subj03_qc`:

1. Press `1` for `QC_Raw`.
2. Press `0` for `QC_Pre`.

Notice that the `unrated` count disappears from the status bar, which now reads `3 / 3   ●`.

Save and close:

1. Select **File > Save**. PyQC writes directly to `practice_ratings.csv` without a file dialog, and the status bar changes to `3 / 3`.
2. Select **File > Quit**.

## 8. Inspect the completed CSV file

Display the saved ratings file in your terminal:

```bash
cat ~/pyqc-practice/practice_ratings.csv
```

The command prints output similar to:

```csv
File,QC_Raw,QC_Pre
/home/<user>/pyqc-practice/subj01_qc.png,4,3
/home/<user>/pyqc-practice/subj02_qc.png,5,4
/home/<user>/pyqc-practice/subj03_qc.png,1,0
```

You now have a completed QC ratings CSV file created and resumed with PyQC. When you finish this tutorial, you can remove `~/pyqc-practice`.

## Next steps

- To manage real QC batches, navigate without rating, and edit specific cells, see [How to generate and resume QC image ratings](../how-to/rate-qc-images.md).
- To replace `QC_Raw` and `QC_Pre` with your own study metrics, see [How to customize rating columns](../how-to/customize-rating-columns.md).
- For every CLI flag, menu item, and shortcut, see [CLI and GUI Controls Reference](../reference/cli-and-controls.md).
