# Library choice

## What I use and why

| Library | When I reach for it |
|---|---|
| pandas | Default for tabular data. Don't fight it. |
| numpy | Underneath pandas, occasionally surfaces (`np.where`, `np.linspace`) |
| matplotlib | Final artifact charts (slides, README, paper) |
| plotly | Exploration (hover, zoom, toggle) |
| seaborn | Statistical plotting (heatmaps, distributions) on top of matplotlib |
| scipy | When I need actual statistics (t-tests, distributions, etc.) |

## What I tried and stopped using

- **Bokeh** — overlap with plotly, fewer users, no compelling difference
- **Altair** — declarative grammar is nice but verbose; slow for large data
- **Dash / Streamlit** — different tool category; these are app frameworks, not viz libraries

## Polars vs pandas

I'm using **pandas 2.x** here because the dataset is small. Polars is genuinely faster on >100MB data and has a saner API in many places. For a real data project I'd evaluate polars first; for a learning notebook with tiny CSVs, pandas is more familiar to readers.

## Why not just jupyter without poetry

Reproducibility. The lockfile means anyone running these notebooks gets the same library versions I had when I wrote them. Without it, "pandas 2.4 added a breaking change to `resample`" surprises happen.
