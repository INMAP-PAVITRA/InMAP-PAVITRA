# (In)tervention (M)odel for (A)ir (P)ollution - PAVITRA

[![Code check](https://github.com/spatialmodel/inmap/actions/workflows/check.yml/badge.svg)](https://github.com/spatialmodel/inmap/actions/workflows/check.yml) [![Coverage Status](https://coveralls.io/repos/github/spatialmodel/inmap/badge.svg?branch=master)](https://coveralls.io/github/spatialmodel/inmap?branch=master) [![Go Reference](https://pkg.go.dev/badge/github.com/spatialmodel/inmap.svg)](https://pkg.go.dev/github.com/spatialmodel/inmap) [![Go Report Card](https://goreportcard.com/badge/github.com/spatialmodel/inmap)](https://goreportcard.com/report/github.com/spatialmodel/inmap)

Visit the InMAP-PAVITRA website at [https://inmap-pavitra.run](https://pavitra.org/)!

## About InMAP-PAVITRA

<p align="justify">
InMAP-PAVITRA is a reduced-complexity air quality model based on InMAP <a href="https://doi.org/10.1371/journal.pone.0176131" target="_blank" rel="noopener noreferrer">(Tessum et al., 2017)</a>, developed and optimized for India. The model estimates annual-average PM<sub>2.5</sub> concentrations from emission inputs using preprocessed meteorological and atmospheric chemistry data. It incorporates an optimized variable-resolution computational grid ranging from 1 km to 64 km, with spatial refinement based on pollutant concentration and population thresholds, as illustrated in Figure 1. The model enables rapid assessment of marginal changes in annual PM<sub>2.5</sub> concentrations with minimal computational expense.
</p>

## Key Features of InMAP-PAVITRA

- **Atmospheric Rate Simplification:** Simplified atmospheric processes for computationally efficient air quality simulations.
- **Optimized Variable Grid Modification:** Fixed variable-resolution grid for comparative assessment of multiple emission scenarios.
- **Indigenous High-Resolution Modelling:** Integration of high-resolution emission datasets with optimized WRF-Chem meteorological and atmospheric chemistry inputs for India.

![alt tag](fig1.jpg?raw=true)
Figure 1: InMAP-PAVITRA spatial discretization of the model domain into variable-resolution grid cells. Left panel: full domain; right panel: a zoomed-in view of the Mumbai Metropolitan Region (MMR), located in the state of Maharashtra, India.

## Getting InMAP-PAVITRA
Download the latest version of InMAP-PAVITRA from the [GitHub Releases](https://github.com/INMAP-PAVITRA/InMAP-PAVITRA/releases) page.

The following files are required to run the model:
- **Model executable:** Select the appropriate executable for your operating system (Linux, Windows, or macOS).
- **Model input data:** Download the corresponding [InMAP-PAVITRA Data](https://drive.google.com/drive/folders/1-OA4D8IF2P1fuO57v2eYlW9eX1yaca2a) file containing the required model input datasets.

Executables labelled `amd64` are compatible with 64-bit Intel and AMD processors. For macOS, select the executable labelled `darwin`.

## Compiling from Source

InMAP-PAVITRA can be compiled directly from its source code. The following instructions are intended for Linux and macOS. Detailed installation, configuration, and model execution instructions are available in the [InMAP-PAVITRA Model User Guide](https://pavitra.org/assets/images/Doc/InMAP-PAVITRA%20Model%20User%20Guide_Public%20Release_Jun%202026.pdf).

### 1. Install prerequisites

- **[Go](https://go.dev/doc/install):** Version v1.21.1 or higher. Install the appropriate version for your system.
- **[Git](https://git-scm.com/):** Required to download the source code.

### 2. Download and compile InMAP-PAVITRA

Clone the repository and compile the model using the following commands:

```bash
# Clone the repository
git clone https://github.com/INMAP-PAVITRA/InMAP-PAVITRA.git

# Navigate to the repository
cd InMAP-PAVITRA

# Compile the model
GO111MODULE=on go build ./cmd/inmap

# Verify the executable
ls -l ./inmap

# Check the installation
./inmap --help
```

Successful compilation generates an executable named `inmap` in the current directory. The executable can be moved to a directory of your choice and used as described in the [Running InMAP-PAVITRA](#running-inmap-pavitra) section.

Detailed installation, configuration, and model execution instructions are available in the [InMAP-PAVITRA Model User Guide](https://pavitra.org/assets/images/Doc/InMAP-PAVITRA%20Model%20User%20Guide_Public%20Release_Jun%202026.pdf).

### 3. Run tests (Optional)

To verify the model implementation, run the following command from the repository directory:

```bash
GO111MODULE=on go test ./... -short
```

## Running InMAP-PAVITRA

1. Download the required model input datasets, including meteorology and chemistry, population, mortality, and emissions data, from the [InMAP-PAVITRA Input Datasets](https://drive.google.com/drive/folders/1-OA4D8IF2P1fuO57v2eYlW9eX1yaca2a) Google Drive folder, extract its contents into your local working directory, and update the corresponding input data paths in the `InMAP-PAVITRA.toml` configuration file.

2. Prepare a custom emissions scenario or use the emissions datasets provided in the above folder. Emissions files should be in [shapefile](http://en.wikipedia.org/wiki/Shapefile) format where the attribute columns correspond to the names of emitted pollutants. The acceptable pollutant names are
`VOC`, `NOx`, `NH3`, `SOx`, and `PM2_5`. Emissions units can be specified in the configuration file (discussed below) and can be short tons per year, kilograms per year, or micrograms per second. The model can handle multiple input emissions files, and emissions can be either elevated or ground level. Files with elevated emissions need to have attribute columns labeled "height", "diam", "temp", and "velocity" containing stack information in units of m, m, K, and m/s, respectively. Emissions will be allocated from the geometries in the shapefile to the InMAP-PAVITRA computational grid.

3. Open and edit the [InMAP-PAVITRA.toml](https://github.com/INMAP-PAVITRA/InMAP-PAVITRA/blob/main/InMAP-PAVITRA.toml) configuration file located in the repository's root directory. Update the input data paths, emissions files, output directory, and required output variables.

4. Run the model using the following command:

   **Linux:**
   ```bash
   ./inmap run steady --config=/path/to/InMAP-PAVITRA.toml
   ```

   **Windows:**
   ```bash
   main.exe run steady --config=/path/to/InMAP-PAVITRA.toml
   ```
	Replace `/path/to/InMAP-PAVITRA.toml` with the actual path to your configuration file.

5. View the program output. The output files are in [shapefile](http://en.wikipedia.org/wiki/Shapefile) format which can be viewed in most GIS programs. One free GIS program is [QGIS](http://www.qgis.org/). By default, InMAP-PAVITRA generates ground-level outputs, but this can be changed using the configuration file.

	Output variables are specified as `OutputVariables` in the configuration file. Each output variable is defined in the configuration file by its name and an expression that can be used to calculate it (in the form VariableName = "Expression"). Output variable names can be chosen by the user, but their corresponding expressions must consist of variables that are understood by InMAP-PAVITRA. Note that output variable names should have a length of 10 characters or less because there is a limit on the allowed length of shapefile field names.

	Model output variables include the following. For a complete list, refer to the [Output Variable Documentation](https://github.com/INMAP-PAVITRA/InMAP-PAVITRA/blob/main/docs/output_options.md).
	* Pollutant concentrations in units of μg m<sup>-3</sup>:
	  	* VOC (`VOC`)
		* NO<sub>x</sub> (`NOx`)
		* NH<sub>3</sub> (`NH3`)
		* SO<sub>x</sub> (`SOx`)
		* Total PM<sub>2.5</sub> (`TotalPM25`; The sum of all PM<sub>2.5</sub> components)
		* Primary PM<sub>2.5</sub> (`PrimaryPM25`)
		* Particulate sulfate (`pSO4`)
		* Particulate nitrate (`pNO3`)
		* Particulate ammonium (`pNH4`)
		* Secondary organic aerosol (`SOA`)
	* Populations of different demographic subgroups are in units of people per grid cell. The included populations may vary depending on input data, but in the default dataset as of this writing the groups included are:
	  * Total population (`TotalPop`)

## Running the Preprocessor

The InMAP-PAVITRA preprocessor converts Chemical Transport Model (CTM) outputs into meteorological and baseline atmospheric chemistry inputs required for model simulations. Preprocessing is required only once for each spatial and temporal domain. Users can configure InMAP-PAVITRA for alternative spatial domains or time periods by preprocessing the corresponding CTM outputs. The preprocessor currently supports **WRF-Chem** and **GEOS-Chem**.
For detailed instructions, refer to:
- [Preprocessor User Guide](docs/cmd/inmap_preproc.md)
- [Preprocessor Configuration](https://godoc.org/github.com/spatialmodel/inmap/inmaputil#ConfigData.Preproc)

## Licensing and Data Sharing

This repository contains data and code from a multi-institute collaboration under the PAVITRA Project. Licensing and sharing terms are under discussion. Please do not distribute without permission.

## Contact and Support

For technical assistance, model-related queries, and further information about InMAP-PAVITRA, please contact:

- **Email:** [pavitra.iitb@gmail.com](mailto:pavitra.iitb@gmail.com)
- **Website:** [https://pavitra.org/](https://pavitra.org/)

© PAVITRA Project.
