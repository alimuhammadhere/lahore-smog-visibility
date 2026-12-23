# Lahore Smog: From PM2.5 to Visibility Collapse

**Question:** How sharply does road visibility fall as Lahore's winter PM2.5 rises, and when does driving become unsafe?

## Why this matters

Lahore's smog season brings motorway closures and pile-ups. Visibility drops non-linearly as particles scatter light. This project models that curve and identifies the PM2.5 level where visibility falls below 200 metres.

## Method

Visibility is modelled with an exponential extinction curve against PM2.5, with fog humidity as a multiplier. The script finds threshold crossings for 500 m and 200 m visibility.

## Data

`data/sample_data.csv` contains 36 months of **illustrative sample data**,
generated to demonstrate the method with realistic seasonal patterns. It is
not measured data and must not be quoted as a real finding.

To make this a real study, replace the sample with: Pakistan EPA Lahore monitors, Motorway Police closure logs, and PMD visibility observations.

## Run it

```bash
python3 src/analysis.py
python3 -m pytest tests/ -q   # optional, if pytest is installed
```

Outputs are written to `results/summary.md` and `results/chart.svg`.
No third-party packages are required; the analysis uses only the Python
standard library.

## Limitations

Illustrative data only. Fog droplet size and particle composition change scattering, so one curve cannot fit every smog episode.

## Author

Ali Muhammad, BSc Computer Science student at SZABIST University, Islamabad.
Part of a series of small real-world data projects about Pakistan.
