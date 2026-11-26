<h2 align="center">
		Coastal Emergency Risks Assessment (CERA) <br/>
		<img src="../logo/cera_150x150.png" width="90" height="90">  <br/><a target="_blank" href="https://cera.coastalrisk.live/">cera.coastalrisk.live</a>
</h2>
<br/>

[← Back to the tutorial index](../README.md)

# CERA Matplotlib Contouring for NetCDF Data

## About this tutorial

This notebook uses Matplotlib to generate contour maps from ADCIRC NetCDF data for storm surge and wave guidance. It shows how to read the mesh and water elevation data, validate the grid and data arrays, and explore the contours interactively.

## Getting Started

For local use, install the shared packages from the repository root with Python 3.15.2:

```bash
python3 -m pip install -r requirements.txt
```

### Jupyter Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CERA-GROUP/Tutorials/blob/main/Creating%20Map%20Contours%20with%20Matplotlib/cera_contour_matplotlib.ipynb)

Open [`cera_contour_matplotlib.ipynb`](cera_contour_matplotlib.ipynb) in Colab or launch it locally from the repository root:

```bash
cd "Creating Map Contours with Matplotlib"
jupyter lab cera_contour_matplotlib.ipynb
```

### Input data

The tutorial includes [`maxele_contouring.63.nc`](maxele_contouring.63.nc) next to the notebook. It contains both the ADCIRC mesh and the `zeta_max` data. In Colab, upload the file to the session before running the cells in order.

Use the sliders in Section 3.1 to adjust the maximum contour value and the number of intervals.

## Example output

The saved examples show how the contour range and number of intervals affect the map.

![Example 1](example_1_plot.png)

30 contour levels, from 0 to the maximum data value of 10.62 m.

![Example 2](example_2_plot.png)

30 contour levels, limited to 0–2 m.

![Example 3](example_3_plot.png)

10 contour levels, limited to 0–1 m.

## License

See the [repository license notice](../README.md#license) for terms and exceptions.
