# How to install PyQC

This guide shows how to install PyQC for local use with `uv` and how to check that the installation works.

## Prerequisites

- A Linux, macOS, or Windows machine with a graphical desktop session.
- Python 3.10 or newer (PyQC targets Python 3.14 in `.python-version`, and `uv` installs a compatible Python version automatically).
- `git` if you plan to clone the repository.

## 1. Install `uv`

If you already have `uv` on your `PATH`, go to step 2.

On Linux or macOS, run:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

On Windows PowerShell, run:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Open a new terminal shell and check that `uv` is available:

```bash
uv --version
```

## 2. Choose an installation method

Select the method that matches how you plan to run PyQC.

### Option A: Run from a local clone

Use this method if you want a self-contained project checkout or plan to modify PyQC.

1. Clone the repository and enter the directory:

   ```bash
   git clone https://github.com/CoBrALab/PyQC.git
   cd PyQC
   ```

2. Create the project virtual environment and install dependencies:

   ```bash
   uv sync
   ```

3. Run PyQC from the repository directory with `uv run`:

   ```bash
   uv run pyqc --version
   ```

### Option B: Install as a standalone command

Use this method if you want to run `pyqc` directly from any directory without `uv run`.

To install directly from GitHub, run:

```bash
uv tool install git+https://github.com/CoBrALab/PyQC.git
```

If you already cloned the repository locally, run this command inside the `PyQC` directory instead:

```bash
uv tool install .
```

If `uv` warns that its tool bin directory is not on your `PATH`, add it with:

```bash
uv tool update-shell
```

Open a new terminal shell before you run `pyqc`.

### Option C: Install into an existing virtual environment

Use this method if you manage your own Python environment for a larger workflow.

From inside a local `PyQC` clone, install the package into your target environment:

```bash
uv pip install .
```

If you want an editable install for development, pass `-e`:

```bash
uv pip install -e .
```

## 3. Check the installation

Run `--version` and `--help` to check that the `pyqc` executable starts cleanly.

If you used Option A, run:

```bash
uv run pyqc --version
uv run pyqc --help
```

If you used Option B or Option C, run:

```bash
pyqc --version
pyqc --help
```

The `--version` command prints `PyQC 0.1.0`. The `--help` command prints the CLI options and keyboard shortcuts.

## Update or remove PyQC

- **Option A (local clone):** pull the latest changes with `git pull`, then run `uv sync`.
- **Option B (`uv tool`):** run `uv tool upgrade pyqc` to update, or `uv tool uninstall pyqc` to remove it.
- **Option C (existing environment):** run `uv pip uninstall pyqc` to remove it.

## Common issues

- **The `pyqc` command is not found after `uv tool install`.** Run `uv tool update-shell` and open a new terminal.
- **PyQC fails to start on Linux over SSH or in a minimal container.** PyQt5 requires an active X11 or Wayland display. Run PyQC in a desktop session or enable X11 forwarding (`ssh -X`).
- **Qt platform libraries are missing on minimal Linux desktops.** Install your distribution's XCB runtime libraries so PyQt5 can load the `xcb` plugin. On Debian or Ubuntu, install `libxcb-xinerama0` and `libxcb-cursor0`.

## Next steps

- If you are new to PyQC, follow [Rate your first batch of QC images](../tutorials/first-qc-session.md).
- To start rating your own images, see [How to generate and resume QC image ratings](rate-qc-images.md).
- For all CLI options, see [CLI and GUI Controls Reference](../reference/cli-and-controls.md).
