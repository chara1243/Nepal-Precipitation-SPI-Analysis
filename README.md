# Nepal Precipitation and Drought Analysis Using Google Earth Engine

## Project Overview

This project analyzes precipitation variability and meteorological drought conditions across Nepal using Google Earth Engine and Python.

The analysis uses PERSIANN-CDR precipitation data from 2000 to 2023.

## Objectives

- Analyze annual precipitation patterns across Nepal.
- Examine seasonal precipitation variability.
- Calculate SPI-3, SPI-6, and SPI-12 at selected locations.
- Assess drought frequency and severity.
- Visualize spatial precipitation anomalies.

## Data Source

- Dataset: PERSIANN-CDR
- Platform: Google Earth Engine
- Spatial resolution: 0.25 degrees
- Study area: Nepal
- Study period: 2000–2023

## Study Locations

1. Kathmandu Valley
2. Pokhara
3. Biratnagar
4. Nepalgunj
5. Jomsom
6. Ilam

## Technologies Used

- Python
- Google Earth Engine
- Xarray
- Xee
- GeoPandas
- Geemap
- NumPy
- Pandas
- Matplotlib
- Standard Precipitation Index

## Repository Structure

```text
Nepal-Precipitation-SPI-Analysis/
│
├── nepal_spi_analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── outputs/
    ├── nepal_annual_precipitation_maps.png
    ├── nepal_seasonal_precipitation.png
    ├── nepal_spi_12month_all_locations.png
    ├── nepal_latest_spi_spatial.png
    └── nepal_drought_frequency.png
```

## Installation

Install the required packages:

```bash
pip install -r requirements.txt
```

## Google Earth Engine Authentication

A registered Google Earth Engine account and Cloud Project are required.

Authenticate and initialize Earth Engine in the notebook before running the analysis.

## Running the Project

1. Clone this repository.
2. Install the required dependencies.
3. Open `nepal_spi_analysis.ipynb` in Jupyter Notebook or Google Colab.
4. Authenticate Google Earth Engine.
5. Update the Earth Engine project ID.
6. Run the notebook cells sequentially.

## Outputs

The project generates annual precipitation maps, seasonal precipitation maps, SPI time-series plots, spatial precipitation anomaly maps, and drought frequency comparisons.

## License

This project is available for academic and research purposes. Please provide appropriate attribution when using the code or results.
