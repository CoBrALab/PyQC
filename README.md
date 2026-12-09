# PyQC

PyQC is a PyQt5 desktop application for researchers and analysts who review Quality Control (QC) images. It shows static and animated images beside a ratings table. You can customize the columns, export numeric ratings (`0`–`9`) to CSV, and resume work across sessions.

![PyQC main window with a ratings table on the left, a QC image mosaic on the right, and progress indicators in the status bar](docs/images/main-window-rating.png)

## Quick start

PyQC uses [uv](https://github.com/astral-sh/uv) to manage Python dependencies.

```bash
git clone https://github.com/CoBrALab/PyQC.git
cd PyQC
uv sync
uv run pyqc --directory /path/to/images
```

New to PyQC? Follow the hands-on tutorial: [Rate your first batch of QC images](docs/tutorials/first-qc-session.md).

## Documentation

Browse the [documentation home](docs/README.md) or select the page you need:

- **Tutorial** (guided first session):
  - [Rate your first batch of QC images](docs/tutorials/first-qc-session.md)
- **How-to guides** (task directions):
  - [How to install PyQC](docs/how-to/install-pyqc.md)
  - [How to generate and resume QC image ratings](docs/how-to/rate-qc-images.md)
  - [How to customize rating columns](docs/how-to/customize-rating-columns.md)
- **Reference** (technical specifications):
  - [CLI and GUI Controls Reference](docs/reference/cli-and-controls.md)
  - [CSV File Format Reference](docs/reference/csv-format.md)

## Development

Run the test suite with:

```bash
uv run pytest
```

If you edit `window1.ui` in Qt Designer, regenerate `window1.py` with `pyuic5` (`window1.ui` promotes the image label to `SaneDefaultsImageLabel`, so no manual edits are required):

```bash
pyuic5 window1.ui -o window1.py
```

## License

PyQC is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
