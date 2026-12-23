# Geographic Centroids Dataset

> **Free open dataset: geographic center coordinates for 196 countries in JSON, GeoJSON, and CSV.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Countries](https://img.shields.io/badge/Countries-196-blue)]()

---

## Files

| File | Format | Description |
|---|---|---|
| [`data/centroids.json`](data/centroids.json) | JSON | Full dataset |
| [`data/centroids.csv`](data/centroids.csv) | CSV | Spreadsheet-ready |
| [`data/centroids.geojson`](data/centroids.geojson) | GeoJSON | GIS-ready |

## Usage

```bash
# Download JSON
curl -O https://raw.githubusercontent.com/country-centers/geographic-centroids-dataset/main/data/centroids.json

# Download CSV
curl -O https://raw.githubusercontent.com/country-centers/geographic-centroids-dataset/main/data/centroids.csv
```

```python
import pandas as pd
df = pd.read_csv('https://raw.githubusercontent.com/country-centers/geographic-centroids-dataset/main/data/centroids.csv')
print(df[['name','latitude','longitude']].head())
```

## Methodology

Area-Weighted Centroid on WGS84 ellipsoid — GADM 4.1 boundary data.
See: [centroid-calculation-methods](https://github.com/country-centers/centroid-calculation-methods)

## License

MIT License · [country-centers.github.io](https://country-centers.github.io)
