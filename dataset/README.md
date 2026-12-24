# TELIX – Dataset

CCS3309 – Big Data | Group 09

## Dataset Overview

This dataset contains historical mobile and fixed broadband performance data in Sri Lanka, extracted from the original Ookla global dataset using PySpark and Shapely.

| Description | Value |
|---|---:|
| Data period | 2019 Q1 – 2026 Q3 |
| Original global records | 301,440,856 |
| Original dataset size | 15.68 GB |
| Original files processed | 62 |
| Sri Lankan records | 771,347 |
| Fixed broadband records | 414,129 |
| Mobile broadband records | 357,218 |
| Columns | 11 |
| Missing values | 0 |
| Duplicate records | 0 |
| Usable next-quarter record pairs | 103,207 |

## Download Dataset

[Google Drive – Dataset Download](![https://drive.google.com/drive/folders/1uWdr5tyRoOmIHrHuHIUD0fIVeWLwLaFf?usp=sharing](image.png))

Available formats: CSV and partitioned Parquet.

## Data Extraction

`01_Ookla_PySpark_Extraction.ipynb` contains the complete data extraction, cleaning, verification and export process.

## Data Sources

- [Ookla Open Data](https://registry.opendata.aws/speedtest-global-performance/)
- [geoBoundaries – Sri Lanka](https://www.geoboundaries.org/api/current/gbOpen/LKA/ADM0/)

The Ookla dataset is licensed under CC BY-NC-SA 4.0. The boundary data is licensed under ODbL 1.0.
