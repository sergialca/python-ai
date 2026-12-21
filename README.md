# python-ai

Python workspace for writing and running code in Jupyter notebooks, managed with [uv](https://docs.astral.sh/uv/).

## Setup

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) if needed, then from the repo root:

```bash
uv sync
uv run python -m ipykernel install --sys-prefix --name python-ai --display-name "python-ai"
```

This creates `.venv`, installs JupyterLab, and registers the **python-ai** kernel.

## Run notebooks

```bash
uv run jupyter lab
```

Open `notebooks/getting_started.ipynb` and select the **python-ai** kernel if prompted.

You can also run a notebook from the terminal:

```bash
uv run jupyter execute notebooks/getting_started.ipynb
```

## Add packages

```bash
uv add <package>
```

Then restart the notebook kernel so it picks up the new dependency.

## Layout

```
notebooks/          Jupyter notebooks
pyproject.toml      Project metadata and dependencies
uv.lock             Locked dependency versions
.python-version     Python version used by uv
```
