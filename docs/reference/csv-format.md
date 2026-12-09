# CSV File Format Reference

This page specifies the CSV format that PyQC reads and writes for Quality Control (QC) ratings.

For task workflows with CSV files, see [How to generate and resume QC image ratings](../how-to/rate-qc-images.md) and [How to customize rating columns](../how-to/customize-rating-columns.md).

## Dialect and encoding

- PyQC reads and writes CSV files with Python's standard `csv.reader` and `csv.writer` (`excel` dialect: comma `,` delimiter, double-quote `"` quoting, `newline=""`).
- On write, PyQC uses the Python `csv.writer` default line terminator (`\r\n`). On read, `csv.reader` accepts both `\n` and `\r\n`.
- Files open with Python's default system text encoding (UTF-8 on modern Linux and macOS).

## Schema

### Header row

Row 1 defines the column names when its first cell equals the exact string `File`:

| Column index | Header value | Required | Constraints |
| --- | --- | --- | --- |
| `0` | `File` | Yes (for named headers) | Exact case-sensitive match (`"File"`). Identifies the image path column. |
| `1..N` | Rating column names | No (default: `QC_Raw`, `QC_Pre`) | Non-empty strings. Empty header cells are stripped on load. |

### Data rows

Each subsequent row corresponds to one image:

| Column index | Value | Empty value | Behavior |
| --- | --- | --- | --- |
| `0` | Image file path | Row skipped | Absolute or relative path to the image file. Rows with an empty column 0 are ignored on load. |
| `1..N` | Rating text | `""` (empty string) | PyQC writes single digits (`0`–`9`) from keyboard input, or `""` for unrated cells. On load, any string value in a rating cell is preserved in the table. |

## Path resolution rules

- **Absolute paths:** preserved as written.
- **Relative paths on load:** resolved relative to the directory that contains the CSV file via `os.path.normpath(os.path.join(csv_dir, file_path))`. They are not resolved relative to the current working directory.
- **Paths on save:** PyQC writes the exact path stored in memory for each row (`self.filelist[row]`).
  - Images loaded via `--directory` or positional arguments keep the path form passed at launch (relative or absolute).
  - Relative paths read from a CSV become normalized absolute paths in memory. PyQC writes those absolute paths on the next save.
- **Table display:** column 0 in the GUI shows only the file stem (`os.path.splitext(os.path.basename(path))[0]`), not the full path or extension.

## Parsing rules and edge cases

| Condition | PyQC behavior |
| --- | --- |
| First cell of row 1 is not `"File"` (headerless CSV) | Treats row 1 as a data row. Sets column count to the maximum row length across the file and assigns header names `File`, `Unknown_QC1`, `Unknown_QC2`, and so on. |
| Blank lines or rows with empty column 0 | Skipped silently on load so the file list stays aligned with table rows. |
| Data row has fewer cells than the header | Empty string `""` fills absent rating cells at the end of the row. |
| Data row has more cells than the header | Extra cells beyond `len(column_names)` are ignored on load. |
| File is empty (0 rows) | Prints `Warning: CSV file is empty.` to standard output and leaves current window state unchanged. |
| File has a header row but 0 valid data rows | Prints `Warning: CSV file has no data rows.` to standard output and leaves current window state unchanged. |
| CSV path does not exist | Raises `FileNotFoundError`. |

## Resume row selection rules

When PyQC loads a CSV file:

1. It scans valid data rows from top to bottom.
2. It selects the first row that contains `""` (empty string) in any rating column (`1..N`).
3. If every rating cell in every row is non-empty, it selects the last row (`len(data_rows) - 1`).
4. It resets the active insertion column to column `1`. This happens even if column `1` on the resumed row already has a value.
5. It resets zoom to default auto-fit and clears the unsaved-changes indicator (`●`).

## Valid examples

### Default columns with partial ratings

```csv
File,QC_Raw,QC_Pre
/data/qc/subj01.png,5,4
/data/qc/subj02.png,3,
/data/qc/subj03.png,,
```

On load, PyQC opens row 2 (`/data/qc/subj02.png`) because `QC_Pre` is empty.

### Custom columns with relative paths (template CSV)

```csv
File,Motion,Contrast,Registration
subj01.png,,,
subdir/subj02.png,,,
```

If this file is saved at `/data/qc/template.csv`, PyQC resolves the image paths to `/data/qc/subj01.png` and `/data/qc/subdir/subj02.png` and opens row 1.

### Headerless CSV

```csv
/data/qc/img_a.jpg,7,8,3
/data/qc/img_b.jpg,9,1,4
```

On load, PyQC assigns headers `File`, `Unknown_QC1`, `Unknown_QC2`, `Unknown_QC3` and opens row 2 (because all rows are rated).

## Related documentation

- [CLI and GUI Controls Reference](cli-and-controls.md)
- [How to generate and resume QC image ratings](../how-to/rate-qc-images.md)
- [How to customize rating columns](../how-to/customize-rating-columns.md)
