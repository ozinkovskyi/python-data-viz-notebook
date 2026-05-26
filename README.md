# python-data-viz-notebook

Small collection of Jupyter notebooks I use to explore data + figure out visualizations. Personal sandbox, not a polished tutorial set.

## Notebooks

| Notebook | What it shows |
|---|---|
| `01-pandas-basics.ipynb` | Loading CSVs, basic reshaping, groupby idioms |
| `02-matplotlib-vs-plotly.ipynb` | Same chart, two libraries — when to reach for each |
| `03-time-series-anomaly.ipynb` | Anomaly detection on a synthetic time series |
| `04-cohort-retention.ipynb` | Retention curves from event data |
| `05-funnel-analysis.ipynb` | Multi-step funnel with drop-off attribution |

## Setup

```bash
poetry install
poetry run jupyter lab
```

Notebooks expect data files in `data/` (a few CSVs in there for the examples). Some notebooks reference `data/private/` which is gitignored — you'd substitute your own.

## Why this exists

I find I learn libraries faster by building a single end-to-end thing with them than by reading docs. These notebooks are the "single end-to-end thing" for the most common data viz tasks I hit.

## Docs

- [Setup notes](./docs/setup.md)
- [Why pandas + matplotlib + plotly](./docs/library-choice.md)
