# How to customize rating columns

This guide shows how to add, rename, remove, and reuse custom rating columns. Use it when the default `QC_Raw` and `QC_Pre` columns do not fit your QC protocol.

## Prerequisites

- PyQC installed (see [How to install PyQC](install-pyqc.md)).
- A loaded set of images or an open PyQC window.

The first column (`File`) is locked and cannot be renamed or removed.

![PyQC window with custom Motion, Contrast, and Artifacts columns and the right-click column header menu open](../images/custom-columns.png)

## Add a rating column

To append a new rating column at the right end of the table:

1. Select **Columns > Add Column**, or right-click any existing rating column header and select **Add Column**.
2. Enter a unique column name in the dialog (default text is `QC_New`).
3. Click **OK**.

PyQC adds the new column with empty cells for every loaded row and marks the session as modified (`●`).

PyQC rejects duplicate column names with a **Duplicate Column** warning and ignores blank names.

## Rename a rating column

To change a rating column header and keep its existing ratings:

1. Right-click the header of the column that you want to rename and select **Rename Column**.
2. Enter the new column name and click **OK**.

You can also click a cell inside the target column first and then select **Columns > Rename Column** from the menu bar.

## Remove a rating column

> **Warning:** Save your CSV file before you remove a column if you might need those ratings later. If you remove a column, PyQC permanently deletes all ratings in that column.

To remove an unwanted rating column:

1. Right-click the header of the column that you want to remove and select **Remove Column**. (Or click a cell in that column and select **Columns > Remove Column**.)
2. Click **Yes** in the **Confirm Remove** dialog.

If you remove all rating columns so only `File` remains, digit keys `0` to `9` do nothing. Select **Columns > Add Column** from the menu bar to add a column back. The context menu on the locked `File` header does not show **Add Column**.

## How custom columns affect rating and saving

- When you press keys `0` to `9`, PyQC fills your rating columns in order from left to right.
- After you enter a rating in the rightmost column, PyQC advances to the next image row.
- If you keep one rating column (for example, `Pass`), each digit keypress rates the current image and advances to the next row.
- When you select **File > Save**, PyQC writes your exact column names in the CSV header row.

## Reuse a custom column schema across batches

When you open a directory or a list of files, PyQC resets the table to the default columns (`File`, `QC_Raw`, `QC_Pre`). To start a new QC batch with custom columns, create a template CSV file before you launch PyQC.

1. Create a CSV file with `File` and your custom column names on row 1. On each remaining row, list one image path and empty rating cells. For example:

   ```csv
   File,Motion,Contrast,Artifacts
   subj01_qc.png,,,
   subj02_qc.png,,,
   subj03_qc.png,,,
   ```

   If you save the CSV in the same directory as the images, relative filenames work directly. PyQC resolves relative paths against the CSV file's directory.

2. Open the template CSV in PyQC:

   ```bash
   pyqc --csv /path/to/qc_images/template.csv
   ```

3. Check that the table headers show `File`, `Motion`, `Contrast`, and `Artifacts` and that PyQC opens row 1 ready for rating.
4. Select **File > Save As** to save the rater's results under a new file name so the original template stays empty.

## Related documentation

- [How to generate and resume QC image ratings](rate-qc-images.md)
- [CSV File Format Reference](../reference/csv-format.md)
- [CLI and GUI Controls Reference](../reference/cli-and-controls.md)
