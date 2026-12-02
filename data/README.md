# Data access

Raw data is not committed. The notebook downloads it into `data/raw/` on first run.

| | |
|---|---|
| Dataset | MODIS Collection 6.1 active fire detections (MCD14ML), standard-quality archive |
| Publisher | NASA LANCE / FIRMS (Fire Information for Resource Management System) |
| Files | One CSV per year for Italy, 2003–2024 |
| URL pattern | `https://firms.modaps.eosdis.nasa.gov/data/country/modis/<YEAR>/modis_<YEAR>_Italy.csv` |
| Access | Public, no login or API key |
| Licence | NASA open data; FIRMS asks users to acknowledge the source |

Manual download of one year:

```sh
mkdir -p data/raw
curl -fL -o data/raw/modis_2008_Italy.csv \
  https://firms.modaps.eosdis.nasa.gov/data/country/modis/2008/modis_2008_Italy.csv
```

The data dictionary is in the notebook (section 2.2).
