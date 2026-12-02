# Predicting next-month vegetation fires in Italy from NASA FIRMS data

CA2 for DBMS71008 Data Analytics (MTU Kerry, Tralee). An individual CRISP-DM project by Daniel Kramnov.

**Question:** can a grid cell's own and neighbouring fire history predict whether it will have a satellite-detected vegetation fire next month?

| | |
|---|---|
| Data | NASA FIRMS MODIS active fire archive (Collection 6.1), Italy, 2003–2024 |
| Unit of analysis | One 0.5° grid cell (about 50 km) in one month |
| Target | At least one vegetation-fire detection in the cell that month (yes/no) |
| Method | Decision tree vs simple baselines, time-based train/test split |

## How to run

Open `notebooks/CA2_Wildfire_Prediction.ipynb` in Google Colab and choose **Runtime → Run all**. The notebook downloads the FIRMS files itself (about 10 MB, no API key), so it needs internet access. Python 3.10+ with pandas, numpy, matplotlib and scikit-learn (see `requirements.txt`; the notebook prints the exact versions it ran with).

## Layout

```
notebooks/   main CRISP-DM notebook
data/        data access instructions (raw files are downloaded, not committed)
docs/        prior work this project builds on
```

## Prior work

This project builds on the NASA Space Apps 2026 hackathon project Flame Nebula, where I was part of the team. What came from there and what is new is listed in [docs/prior_work.md](docs/prior_work.md).

## Status

- [x] Business Understanding
- [x] Data collection
- [ ] Data Understanding
- [ ] Data Preparation
- [ ] Modelling
- [ ] Evaluation and Deployment
- [ ] Paper

## Licence

Code: MIT. Data: NASA FIRMS, open data. See [data/README.md](data/README.md) for citation.
