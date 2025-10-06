# Education & Care Project (NSW/Australia)

Exploratory data analysis and spatial visualization of Australian early childhood education and care services. The notebook analyzes service quality ratings, capacity, operating hours, and accessibility (e.g., distances to transport), and includes a choropleth map of average quality rating by postcode using ABS 2021 POA boundaries.

## What’s inside

- [`child_edu_project_code.ipynb`](/child_edu_project_code.ipynb/) — main analysis notebook (EDA, cleaning, visuals, and a spatial choropleth map)
- `edu_dataset.csv` — base dataset of services used in the analysis
- `MB_2021_AUST.xlsx`, `POA_2021_AUST.xlsx`, `UCL_SOSR_SOS_2021_AUST.xlsx` — ABS lookup tables used to link areas
- `POA_2021_AUST_GDA2020_SHP/` — ABS 2021 Postcode (POA) shapefile (GDA2020) used for the map
- Generated figures (PNG): `rating_by_state.png`, `rating_by_service_type.png`, `quality_vs_distance.png`, `capacity_by_rating.png`, `hours_by_rating.png`, `approval_trends.png`, `nsw_quality_map.png`, `distance_outliers_boxplot.png`, etc.

## Environment setup

You can use Conda (recommended for GeoPandas/GDAL stack on Windows) or pip.

### Option A: Conda (recommended)

1) Install Anaconda or Miniconda.
2) Create the environment from the provided file:

```bash
conda env create -f environment.yml
conda activate edu-care
```

This installs: Python 3.11, pandas, numpy, matplotlib, seaborn, geopandas, openpyxl, and Jupyter.

### Option B: pip

GeoPandas and its dependencies are easier with Conda on Windows. If you prefer pip, try:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install pandas numpy matplotlib seaborn geopandas openpyxl jupyter
```

If you encounter issues installing GeoPandas on Windows, prefer the Conda setup above.

## How to run

- Open `child_edu_project_code.ipynb` in VS Code (with the Python + Jupyter extensions) or Jupyter Lab/Notebook.
- Ensure the environment/kernel is the one you created (`edu-care`).
- Run all cells. The notebook will generate and save figures as PNGs in the repo root.
- The spatial section expects the POA shapefile at `POA_2021_AUST_GDA2020_SHP/POA_2021_AUST_GDA2020.shp`.

## Key visualizations

- Ratings by state and service type
- Capacity by quality rating and hours by rating
- Relationship between quality and distance to transport
- NSW choropleth map of average quality rating by POA (Postcode)

## Data sources and acknowledgements

- ABS Australian Statistical Geography Standard (ASGS), 2021: POA boundaries (GDA2020) and related lookups. Files are included here for reproducibility. For more information, see the Australian Bureau of Statistics.
- Base education and care dataset is provided in `edu_dataset.csv` for reproducibility in this project context.

## Reproducibility notes

- If you run into issues with the geospatial stack (GDAL/Fiona/PROJ), use the Conda environment. It bundles compatible binaries for Windows.
- `pd.read_excel` requires `openpyxl` (included via the environment).

## License

No license is specified. If you plan to reuse or distribute, consider adding a LICENSE file.

## Author

Xijie Zhang
