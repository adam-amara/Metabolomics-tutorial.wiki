# Welcome to the Metabolomics-tutorial wiki!

**Background**: Metabolomics aims to measure and characterise the complex composition of metabolites in a biological system. Metabolomics studies involve sophisticated analytical techniques such as mass spectrometry and nuclear magnetic resonance spectroscopy and generate large amounts of high-dimensional and complex experimental data. Open source processing and analysis tools are of major interest in light of innovative, open and reproducible science. The scientific community has developed a wide range of open-source software, providing freely available advanced processing and analysis approaches.

We have collected over time and collectively a large number of tools used in the field of metabolomics summarized via metaRbolomics Repository. The [online book](https://rformassspectrometry.github.io/metaRbolomics-book/) includes active code that is executed upon each build. The material, unless explicitly otherwise stated, is CC-BY 4.0 licenced.

## Docker images

There is a docker image that contains the built environment to render the book at:
https://hub.docker.com/repository/docker/sneumann/metarbolomics-book-base Output directory and output format are configurable via environment variables.

What is Docker? [get started](https://docs.docker.com/get-started/overview/)

## Also check:

https://stackoverflow.com/questions/44143110/visualizing-r-function-dependencies

https://cran.r-project.org/web/packages/miniCRAN/vignettes/miniCRAN-dependency-graph.html

https://cran.r-project.org/web/packages/pkgnet/vignettes/pkgnet-intro.html pkgnet can analyze any R package locally installed. (Run installed.packages() to see the full list of packages installed on your system.)

An overview [overview](https://www.youtube.com/watch?v=LfmkZ1HmJnE&feature=youtu.be) youtube presented by Steffen Neumann

## Building the book

The travisScript.sh uses the Docker image and builds the book in the build directory.

Simply run

`./travisScript.sh`

to build the book. The output will be saved in the build/public directory.

`docker pull sneumann/metarbolomics-book-base`



