<h2 align="center">
		Coastal Emergency Risks Assessment (CERA) <br/>
		<img src="../logo/cera_150x150.png" width="90" height="90">  <br/><a target="_blank" href="https://cera.coastalrisk.live/">cera.coastalrisk.live</a>
</h2>
<br/>

[← Back to the tutorial index](../README.md)

# Visualizing Multiple NHC Tracks with Matplotlib

## About this tutorial

Load the master ATCF best-track catalog, color each track segment by maximum sustained wind, and export one overview map.

## Getting Started

For local use, install the shared packages from the repository root with Python 3.15.2:

```bash
python3 -m pip install -r requirements.txt
```

### Jupyter Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CERA-GROUP/Tutorials/blob/main/Visualizing%20Multiple%20NHC%20Tracks%20with%20Matplotlib/cera_multiple_tracks.ipynb)

Open [`cera_multiple_tracks.ipynb`](cera_multiple_tracks.ipynb) in Colab or launch it locally from the repository root:

```bash
cd "Visualizing Multiple NHC Tracks with Matplotlib"
jupyter lab cera_multiple_tracks.ipynb
```

### Input data

* [`tracks/storm_dat_files.csv`](tracks/storm_dat_files.csv) lists the cataloged storms and their `.dat` filenames.
* The track files live under `tracks/{year}_{storm}/bal*.dat`. In Colab, make the `tracks/` folder available to the session before running the notebook.

Run the cells in order. To change the data path, output filename, resolution, format, or branding, edit the options in Section 2.1.

## Example output

![All storm best tracks](example_1_plot.png)

## License

See the [repository license notice](../README.md#license) for terms and exceptions.
