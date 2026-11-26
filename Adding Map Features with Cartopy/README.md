<h2 align="center">
		Coastal Emergency Risks Assessment (CERA) <br/>
		<img src="../logo/cera_150x150.png" width="90" height="90">  <br/><a target="_blank" href="https://cera.coastalrisk.live/">cera.coastalrisk.live</a>
</h2>
<br/>

[← Back to the tutorial index](../README.md)

# Geospatial Data Visualization: Introduction to Cartopy

## About this tutorial

This tutorial focuses on the Cartopy library, a powerful tool for geospatial data visualization in Python. It guides you through the fundamentals of creating maps with varying projections, overlaying coordinate points on those maps, and customizing their appearance. It is a stepping stone for those interested in geospatial data visualization, providing a hands-on approach to the Cartopy library.

## Getting Started

For local use, install the shared packages from the repository root with Python 3.15.2:

```bash
python3 -m pip install -r requirements.txt
```

### Jupyter Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CERA-GROUP/Tutorials/blob/main/Adding%20Map%20Features%20with%20Cartopy/cera_cartopy.ipynb)

Open [`cera_cartopy.ipynb`](cera_cartopy.ipynb) in Colab or launch it locally from the repository root:

```bash
cd "Adding Map Features with Cartopy"
jupyter lab cera_cartopy.ipynb
```

Run the cells in order.

### Input data

* [`water_level_stations.csv`](water_level_stations.csv) is bundled next to the notebook. In Colab, upload it to the session before running the cells. The notebook needs internet access for the CERA logo and any Cartopy map data not already cached.

To use another CSV, update `csv_file` in Section 1.2. The file must contain these columns:

```text
station_id, lat, lon
```

## Example output

![Background map with water level stations](example_1_plot.png)

## License

See the [repository license notice](../README.md#license) for terms and exceptions.
