
# Hackathon Tutorials
The dataset tutorials follow a consistent workflow covering data  access, loading, exploration, analysis and visualisation, with 
supporting explanations and guidance on interpreting the results.

## Available notebooks

| Notebook | Dataset | Status |
|---|---|---|
| [01_air_temp.ipynb](01_air_temp.ipynb) | IMAGO Air Temperature (MSOA) | Available |
| [02_rgb.ipynb](02_rgb.ipynb) | RGB Greenspace (LSOA) | Available |
| [03_lst_sentinel3.ipynb](03_lst_sentinel3.ipynb) | Sentinel-3 LST, ~1 km (MSOA) | Available |
| [04_lst_nceo.ipynb](04_lst_nceo.ipynb) | NCEO LST, ~100 m (LSOA) | Outline (data in production) |
| [05_eodh_data_access.ipynb](05_eodh_data_access.ipynb) | Accessing Sentinel-2 ARD and Landsat LST through EODH | Available |
| [06_population_imd_acquire.ipynb](06_population_imd_acquire.ipynb) | Census 2021 population and Indices of Deprivation 2025: building the tables | Available |
| [07_population_imd_explore.ipynb](07_population_imd_explore.ipynb) | Population and deprivation: exploring, mapping and matching with greenspace | Available |

The remaining notebooks will be uploaded once the corresponding datasets are ready.
## Population and deprivation notebooks

The population and deprivation tables cover Census 2021 population (total, age, tenure) and the English Indices of Deprivation 2025 for the North East Mayoral Strategic Authority area, at LSOA level and aggregated to MSOA.

- **`06_population_imd_acquire.ipynb`** downloads the source data and builds the tables. You do not need to run it to take part: its outputs are already in [`data/`](../data). It is here so you can see how the data were made, check them, or rebuild them. Outputs: `data/ne_lsoa_population_imd.csv`, `data/ne_msoa_population_imd.csv`, `data/ne_population_imd_variables.csv`. Raw downloads are cached in `data/raw/`, which is not committed to the repository.
- **`07_population_imd_explore.ipynb`** starts from the saved tables: exploring and mapping them, a worked example of matching them with the Imago RGB greenspace product (who lives in the least green places?), moving LSOA data up to MSOA, and the join patterns for other products.

To run them, open the notebook in Jupyter from the repository folder and run the cells in order. `06` needs `pandas` and `requests`; `07` needs `pandas`, `geopandas` and `matplotlib`:

``` bash
conda activate <your-env>
jupyter lab
```

## To Do

- [ ] Update the RGB tutorial with the direct dataset link from the IMAGO Data Catalogue following the product release.
- [ ] Update the Sentinel-3 LST tutorial with the direct dataset links for summer daytime and night-time products following their release.
- [ ] Complete the NCEO LST tutorial outline (`04_lst_nceo.ipynb`, cells marked TODO) once the dataset is available.
## Data location and paths

The notebooks currently use relative data paths based on the following folder structure used for development and testing:

```text
IMAGO_Hackathon/
├── data/
│   ├── air_temperature/
│   ├── rgb/
│   ├── lst_sentinel3/
│   └── lst_nceo/
└── notebooks/
```

The data paths will be reviewed and updated as needed once the datasets and notebooks are transferred to the allocated team EODH workspaces.

The EODH data access notebook retrieves Sentinel-2 ARD and Landsat LST directly from the online catalogue.

## Purpose

These notebooks provide a starting point for participants to access, understand and visualise the available datasets. Further analysis and exploration will be carried out by participants according to their selected hackathon challenges.

