# Data Directory

This directory is intentionally not tracked in Git due to file size (~200 MB).

## How to get the data

1. **Raw dataset** — Download `major-crime-indicators.csv` from one of:
   - [TPS Public Safety Data Portal](https://data.torontopolice.on.ca/datasets/TorontoPS::community-safety-indicators-open-data/)
   - [City of Toronto Open Data](https://open.toronto.ca/dataset/major-crime-indicators/)

2. Place it at:
   ```
   data/raw/major-crime-indicators.csv
   ```

3. Run the notebook — it will automatically generate the processed 2020–2025 subset at:
   ```
   data/processed/csi_mci_2020_2025.csv
   ```

## Dataset Details

| Property | Value |
|---|---|
| Full dataset size | 452,949 records (2014–2025) |
| Subset used | 241,451 records (2020–2025) |
| Target variable | `MCI_CATEGORY` (5 classes) |
| License | [TPS Open Data Terms of Service](https://data.torontopolice.on.ca/pages/open-data-terms-of-service) |
