# Introduction to Linux and Python

Materials for the two-session class at the 21st Synthesis Imaging Workshop.

Session 1 covers the Linux command line. Session 2 covers Python for scientific computing.

---

## Files

| File | What it is |
|---|---|
| `intro_bash_followalong.ipynb` | Notebook for Session 1 (command line) |
| `intro_python_followalong.ipynb` | Notebook for Session 2 (Python) |
| `intro_python_reference.ipynb` | Fully worked reference notebook for Session 2 |
| `slides/slides_bash.html` | Slides for Session 1 |
| `slides/slides.html` | Slides for Session 2 |

Open the slides in a browser. No internet connection is required. Work in the notebooks alongside them.

---

## Getting the materials

You will need git installed. On Linux it is available via your package manager. On macOS install it via Xcode command line tools (`xcode-select --install`) or Homebrew. On Windows install Git for Windows from https://git-scm.com.

Clone the repository:

```bash
git clone <repo-url>
cd introlinuxpython
```

---

## Requirements

- Python 3.12 or newer
- numpy, matplotlib, astropy, jupyter
- uv (used for package management in later workshop sessions)

Choose one of the options below. Option 1 (pixi) is recommended if this is your first time setting up a Python environment. Option 2 (uv) is a good choice if you are already comfortable with the command line. Option 3 (pip and venv) works on any machine that already has Python 3.12 installed and does not require installing additional tools.

---

## Option 1: pixi

pixi manages the full environment from a single `pixi.toml` file. It installs its own Python and all dependencies, so you do not need a prior Python installation.

Install pixi:

```bash
curl -fsSL https://pixi.sh/install.sh | bash
```

Then restart your terminal, or run:

```bash
source ~/.bashrc    # on Linux
source ~/.zshrc     # on macOS
```

In the repository directory, install the environment and launch Jupyter:

```bash
pixi install
pixi run notebook
```

To open JupyterLab instead:

```bash
pixi run lab
```

pixi also installs `uv` into the environment, so it will be available for later workshop sessions without any additional steps.

---

## Option 2: uv

uv is a fast Python package manager. It creates a local virtual environment from `pyproject.toml`.

Install uv:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then restart your terminal, or run:

```bash
source ~/.bashrc    # on Linux
source ~/.zshrc     # on macOS
```

In the repository directory, create the environment and install dependencies:

```bash
uv sync
```

Launch Jupyter:

```bash
uv run jupyter notebook
```

Or JupyterLab:

```bash
uv run jupyter lab
```

uv is already listed as a dependency and will be available in the environment for later workshop sessions.

---

## Option 3: pip and a virtual environment

This works on any machine that already has Python 3.12 or newer installed, with no additional tools required.

On Linux or macOS:

```bash
python3 -m venv synthesis-env
source synthesis-env/bin/activate
pip install numpy matplotlib astropy jupyter uv
jupyter notebook
```

On Windows:

```bash
python -m venv synthesis-env
synthesis-env\Scripts\activate
pip install numpy matplotlib astropy jupyter uv
jupyter notebook
```

This installs `uv` as well so it is available for later workshop sessions.

To deactivate the environment when you are done:

```bash
deactivate
```

---

## Option 4: Google Colab

No installation needed. Go to https://colab.research.google.com, upload the notebook you want to work with, and add this cell at the top to install astropy:

```python
!pip install astropy
```

---

## Verifying your setup

After installation, run this in a notebook cell or in the terminal to confirm everything is working:

```python
import numpy, matplotlib, astropy, jupyter
print(numpy.__version__, astropy.__version__)
```

If you see version numbers with no errors, you are ready.
