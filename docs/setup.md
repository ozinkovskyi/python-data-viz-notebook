# Setup

## First time

```bash
poetry install
poetry run jupyter lab
```

JupyterLab opens at http://localhost:8888 with a token. The terminal output has the URL with token embedded.

## Running a single notebook from CLI

```bash
poetry run jupyter nbconvert --to notebook --execute --inplace notebooks/01-pandas-basics.ipynb
```

This is what CI does on every PR to ensure notebooks still execute end-to-end.

## Keeping outputs out of git

I commit notebooks WITH cell outputs included — it's how I share visualizations on GitHub without recipients needing to run anything.

If you'd prefer to strip outputs (cleaner diffs), add a pre-commit hook:

```bash
pip install nbstripout
nbstripout --install
```

This trades easier diffs for "GitHub doesn't show the chart" — your tradeoff.

## Library choices

See [library-choice.md](./library-choice.md).
