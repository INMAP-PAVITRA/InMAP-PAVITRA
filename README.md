# (In)tervention (M)odel for (A)ir (P)ollution - PAVITRA

[![Code check](https://github.com/spatialmodel/inmap/actions/workflows/check.yml/badge.svg)](https://github.com/spatialmodel/inmap/actions/workflows/check.yml) [![Coverage Status](https://coveralls.io/repos/github/spatialmodel/inmap/badge.svg?branch=master)](https://coveralls.io/github/spatialmodel/inmap?branch=master) [![Go Reference](https://pkg.go.dev/badge/github.com/spatialmodel/inmap.svg)](https://pkg.go.dev/github.com/spatialmodel/inmap) [![Go Report Card](https://goreportcard.com/badge/github.com/spatialmodel/inmap)](https://goreportcard.com/report/github.com/spatialmodel/inmap)

Visit the InMAP-PAVITRA website at [https://inmap-pavitra.run](https://pavitra.org/)!

## About InMAP-PAVITRA

<p align="justify">
InMAP-PAVITRA is a reduced complexity air quality model based on InMAP with an India-specific optimized model configuration. As with other air quality models, it converts input emissions into annual PM<sub>2.5</sub> concentration using preprocessed meteorology and chemistry. It supports variable resolution grids allocating finer grid sizes where the population is denser. Grid-cell size varies as shown in Figure 1, ranging from smaller grid cells in urban areas to larger grid cells in rural areas. This variable resolution grid is used to simulate population exposures to PM<sub>2.5</sub> with high spatial resolution while minimizing computational expense.
</p>

## Key Features of InMAP-PAVITRA

- **Atmospheric Rate Simplification:** Simplified atmospheric processes for computationally efficient air quality simulations.
- **Frozen Grid Modification:** Fixed variable-resolution grid for consistent emission scenario assessments.
- **Indigenous High-Resolution Modelling:** India-specific spatial datasets tailored to regional atmospheric and geographical characteristics.

![alt tag](fig1.jpg?raw=true)
Figure 1: InMAP-PAVITRA spatial discretization of the model domain into variable resolution grid cells. Left panel: full domain; right panel: a zoomed-in view of the Mumbai Metropolitan Region (MMR), located in the state of Maharashtra, India.

## Getting InMAP-PAVITRA
Download the latest version of InMAP-PAVITRA from the [GitHub Releases](https://github.com/INMAP-PAVITRA/InMAP-PAVITRA/releases) page.

The following files are required to run the model:
- **Model executable:** Select the appropriate executable for your operating system (Linux, Windows, or macOS).
- **Model input data:** Download the corresponding `evaldata_vX.X.X.zip` file containing the required model input datasets.

Executables labelled `amd64` are compatible with 64-bit Intel and AMD processors. For macOS, select the executable labelled `darwin`.

## Compiling from source

You can also compile InMAP-PAVITRA from its source code. The instructions here are specific to Linux or Mac computers; other systems should work with minor changes to the commands below. Refer [here](http://golang.org/doc/install#requirements) for a list of theoretically supported systems.

1. Install the [Go compiler](http://golang.org/doc/install), version 1.11 or higher. Make sure you install the correct version (64 bit) for your system. It may be useful to go through one of the tutorials to make sure the compiler is correctly installed.

3. Install the [git](http://git-scm.com/) version control program, if it is are not already installed.

4. Download and install the main program:

	``` bash
	git clone https://github.com/INMAP-PAVITRA/InMAP-PAVITRA.git # Download the code.
	cd InMAP-PAVITRA # Move into the InMAP-PAVITRA directory
	GO111MODULE=on go build ./cmd/inmap 
 	ls -l ./inmap # Compile the InMAP-PAVITRA executable.
 	./inmap run steady # Run a test to make sure InMAP is installed correctly
	```

	There should now be a file named `inmap` or `inmap.exe` in the current dirctory. This is the inmap executable file. It can be copied or moved to any directory of your choosing and run as described below in "Running InMAP-PAVITRA". Detailed instructions to run the model are provided in the user guide [here](https://pavitra.org/assets/images/Doc/InMAP-PAVITRA%20Model%20User%20Guide_Public%20Release_Jun%202026.pdf).

5. Optional: run the tests:

	``` bash
	cd /path/to/inmap # Move to the directory where InMAP-PAVITRA is downloaded,
	# if you are not already there.
	GO111MODULE=on go test ./... -short
	```

## Compiling from Source

InMAP-PAVITRA can be compiled directly from its source code. The following instructions are intended for Linux and macOS. Other operating systems may require minor modifications.

### 1. Install prerequisites

- **[Go](https://go.dev/doc/install):** Version 1.11 or higher. Install the appropriate version for your system.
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

For detailed model setup, configuration, and execution instructions, refer to the [InMAP-PAVITRA Model User Guide](https://pavitra.org/assets/images/Doc/InMAP-PAVITRA%20Model%20User%20Guide_Public%20Release_Jun%202026.pdf).

### 3. Run tests (Optional)

To verify the model implementation, run the following command from the repository directory:

```bash
GO111MODULE=on go test ./... -short
```

## Running InMAP-PAVITRA

1. Make sure that you have downloaded the InMAP-PAVITRA input data files: `evaldata_vX.X.X.zip` from the [InMAP-PAVITRA page](https://github.com/INMAP-PAVITRA/InMAP-PAVITRA), where X.X.X corresponds to a version number. The data files may need to be downloaded from a separate link included in the release information rather than directly from the release page.

3. Create an emissions scenario or use one of the evaluation emissions datasets available in the `evaldata_vX.X.X.zip` files on the [InMAP-PAVITRA page](https://github.com/INMAP-PAVITRA/InMAP-PAVITRA). Emissions files should be in [shapefile](http://en.wikipedia.org/wiki/Shapefile) format where the attribute columns correspond to the names of emitted pollutants. The acceptable pollutant names are
`VOC`, `NOx`, `NH3`, `SOx`, and `PM2_5`. Emissions units can be specified in the configuration file (discussed below) and can be short tons per year,  kilograms per year, or micrograms per second. The model can handle multiple input emissions files, and emissions can be either elevated or ground level. Files with elevated emissions need to have attribute columns labeled "height", "diam", "temp", and "velocity" containing stack information in units of m, m, K, and m/s, respectively. Emissions will be allocated from the geometries in the shape file to the InMAP-PAVITRA computational grid.

1. Make a copy of the [configuration file template](eval/nei2005Config.toml) and edit it if desired, keeping in mind that you will either need to set the `evaldata` environment variable to the directory you downloaded the evaluation data to, or replace all instances of `${evaldata}` in the configuration file with the path to that directory. You must also ensure that the directory `OutputFile` is to go in exists. Refer to the documentation [here](docs/cmd/inmap.md) for information about other configuration options. The configuration file is a text file in [TOML](https://github.com/toml-lang/toml) format, and any changes made to the file will need to conform to that format or the model will not run correctly and will produce an error.

2. Run the program:

		inmapXXX run steady --config=/path/to/configfile.toml
	where `inmapXXX` is replaced with the executable file that you [downloaded](https://github.com/INMAP-PAVITRA/InMAP-PAVITRA). For some systems you may need to type `./inmapXXX` instead. If you compiled the program from source, the command will just be `inmap` for Linux or Mac systems and `inmap.exe` for Windows systems.

	The above command runs the model in the most typical mode. For alternative run modes and other command options refer [here](docs/cmd/inmap.md).

3. View the program output. The output files are in [shapefile](http://en.wikipedia.org/wiki/Shapefile) format which can be viewed in most GIS programs. One free GIS program is [QGIS](http://www.qgis.org/). By default, the InMAP-PAVITRA only outputs ground-level, but this can be changed using the configuration file.

	Output variables are specified as `OutputVariables` in the configuration file. Each output variable is defined in the configuration file by its name and an expression that can be used to calculate it (in the form VariableName = "Expression"). Output variable names can be chosen by the user, but their corresponding expressions must consist of variables that are understood by InMAP-PAVITRA. Note that output variable names should have a length of 10 characters or less because there is a limit on the allowed length of shapefile field names.

	There is a complete list of built-in variables [here](docs/output_options.md). Some examples include:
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
	  * total population (`TotalPop`)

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
