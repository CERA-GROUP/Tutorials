<h2 align="center">
		Coastal Emergency Risks Assessment (CERA) <br/>
		<img src="../logo/cera_150x150.png" width="90" height="90">  <br/><a target="_blank" href="https://cera.coastalrisk.live/">cera.coastalrisk.live</a>
</h2>
<br/>

[← Back to the tutorial index](../README.md)

# A Beginner's Guide to Analyzing ADCIRC NetCDF Data with Python

## About this tutorial

Scientific geospatial datasets like climatological or oceanographic model results can sometimes grow in complexity and data volume very quickly. It can become challenging to work with the huge amount of outputs if the data is simulated over large geographic regions or is generated multiple times per day. The NetCDF format provides a solution for efficient data management by storing the datasets in a well-organized manner that allows a successful data analysis in a user-friendly way. This tutorial explains the structure of a NetCDF file using the Python library NetCDF4.

## Getting Started

For local use, install the shared packages from the repository root with Python 3.15.2:

```bash
python3 -m pip install -r requirements.txt
```

### Jupyter Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CERA-GROUP/Tutorials/blob/main/Analyzing%20NetCDF%20Files/cera_netcdf.ipynb)

Open [`cera_netcdf.ipynb`](cera_netcdf.ipynb) in Colab or launch it locally from the repository root:

```bash
cd "Analyzing NetCDF Files"
jupyter lab cera_netcdf.ipynb
```

### Input data

The tutorial includes [`maxele.63.nc`](maxele.63.nc) next to the notebook. In Colab, upload the file to the session before running the cells in order.

To inspect a different file, update the filename in Sections 1.2 and 2.1.

## Example output

The notebook displays the dataset structure, variable metadata, dimensions, shapes, sample values, and data ranges in its cell outputs.

## License

See the [repository license notice](../README.md#license) for terms and exceptions.
