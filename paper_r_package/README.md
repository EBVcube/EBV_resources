This directory contains the R code accompanying the manuscript *ebvcube: An R package for multidimensional geospatial data of Essential Biodiversity Variables*.

The example presented in Section 3 of the manuscript demonstrates how to discover, access, analyse, visualise and create EBVCubes using the `ebvcube` R package

The workflow uses the [Global trends in biodiversity (BES-SIM cSAR-iDiv)](https://portal.geobon.org/ebv-detail?id=30) dataset, available through the [EBV Data Portal](https://portal.geobon.org/), to illustrate changes in bird species richness across space, time and future scenarios.

## Running the notebook

1.  Clone or download this repository.
2.  Navigate to the `paper_r_package` directory.
3.  Open `paper_r_package.Rproj` in RStudio.
4.  Install the required R packages.
5.  Open `ebvcube_worked_example.Rmd`.
6.  Run the code chunks sequentially or click Knit to generate the complete HTML document.

The example was developed using ebvcube version 0.6.0. An internet is required to download the example dataset and its associated metadata from the EBV Data Portal.

## Requirements

-   R \>= 4.2.0
-   ebvcube \>= 0.6.0
-   terra
-   rmarkdown
-   knitr
-   Internet connection to download the example dataset and metadata from the EBV Data Portal.

## Reproducibility

The worked example was developed and tested using ebvcube version 0.6.0.

The dataset and associated metadata are downloaded directly from the EBV Data Portal. All downloaded and generated netCDF files are stored in R's temporary directory.

No manual configuration of file paths is required.

The R session information and package versions are provided at the end of the rendered HTML document.

## License

The code accompanying this manuscript is released under the [GNU General Public License v3.0](../LICENSE).
