# STURM-Flood Dataset Exploration

**Contributor:** AbirAgarwal  
**Task:** DisasterLens — Acquire and Explore the Dataset  
**Dataset:** STURM-Flood (Zenodo record 12748983)

## Dataset overview

STURM-Flood is an open dataset for flood-extent mapping using Sentinel-1 SAR and Sentinel-2 optical imagery with water-mask annotations. The published dataset description reports 21,602 Sentinel-1 tiles and 2,675 Sentinel-2 tiles, each 128 × 128 pixels at 10 m resolution, covering 60 flood events.

- Dataset record: https://zenodo.org/records/12748983
- Dataset paper: https://doi.org/10.1080/20964471.2025.2458714
- Official project code: https://github.com/STURM-WEO/STURM-Flood

## Exploration notebook

Open `sturm_flood_dataset_exploration.ipynb` and run it after downloading and extracting the dataset locally. The notebook:

1. Recursively inventories files and identifies GeoTIFF rasters.
2. Reports raster dimensions, band counts, dtypes, CRS, transform, resolution and nodata.
3. Summarizes pixel-value ranges and unique mask values for representative files.
4. Displays representative Sentinel-1, Sentinel-2 and mask rasters when they can be identified.
5. Saves an inventory CSV and sample visualizations under `outputs/`.

The notebook is designed to tolerate variations in extracted folder names. Set `DATA_ROOT` in the first configuration cell if automatic discovery does not find the extracted dataset.

## Important reproducibility note

The published tile counts and resolution above are dataset-level facts from the Zenodo record. The notebook's local file counts, raster properties, pixel statistics and visualizations are computed from the actual files on the machine where it is run. No local raster measurements or sample visualizations are claimed in this README before the notebook has been executed against the dataset.

The dataset archive is approximately 4 GB. It is intentionally not included in this repository.

## Requirements

Python 3.10+ recommended.

```bash
pip install rasterio numpy pandas matplotlib pillow
```

## Expected output

After a successful run:

- `outputs/raster_inventory.csv`
- `outputs/sample_visualizations/` — PNG previews of representative rasters
- Printed summaries in the notebook

## Citation

Notarangelo, N. M., Wirion, C., & van Winsen, F. (2025). *STURM-Flood: A curated dataset for deep learning-based flood extent mapping leveraging Sentinel-1 and Sentinel-2 imagery*. Big Earth Data. https://doi.org/10.1080/20964471.2025.2458714

Dataset license: Creative Commons Attribution 4.0 International (CC BY 4.0).
