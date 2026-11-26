<h2 align="center">
		Coastal Emergency Risks Assessment (CERA) <br/>
		<img src="../logo/cera_150x150.png" width="90" height="90">  <br/><a target="_blank" href="https://cera.coastalrisk.live/">cera.coastalrisk.live</a>
</h2>
<br/>

[← Back to the tutorial index](../README.md)

# Visualizing a Single NHC Track with Matplotlib

## About this tutorial

Render one ATCF best-track file into a publication-style map.

## Getting Started

For local use, install the shared packages from the repository root with Python 3.15.2:

```bash
python3 -m pip install -r requirements.txt
```

### Jupyter Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CERA-GROUP/Tutorials/blob/main/Visualizing%20a%20Single%20NHC%20Track%20with%20Matplotlib/cera_single_track.ipynb)

Open [`cera_single_track.ipynb`](cera_single_track.ipynb) in Colab or launch it locally from the repository root:

```bash
cd "Visualizing a Single NHC Track with Matplotlib"
jupyter lab cera_single_track.ipynb
```

### Input data

[`bal142024.dat`](bal142024.dat) is the bundled Milton (2024) ATCF best-track file. In Colab, upload it to the session before running the cells in order.

To plot a different storm, replace `bal142024.dat` and update `STORM_NAME` and `YEAR` in Section 2.1. Set `DPI` there to change the saved image resolution.

## Example output

![Milton (2024) best track](example_1_plot.png)

## License

See the [repository license notice](../README.md#license) for terms and exceptions.
