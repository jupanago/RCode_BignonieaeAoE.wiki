# Setting the R project

Several functions were written to analyze the outputs of NDM/VNDM and can be seen in detail in the source files below.

```
# 1. Loading functions to explore the NDM/VNDM results and R libraries ####

source("./R/NDM_inputfiles.R")
source("./R/NDM_intoR.R")
source("./R/NDM_visualization.R")
source("./R/NDM_tables.R")
source("./R/NDM_acomparison.R")

## Libraries

The following libraries are used in this R project. Please install them first before executing the code below.

install.packages(c("readxl", "tidyverse", "ggpubr", "gtable", "ggthemes", "ggalt", "viridis",  "raster", "rgdal", "sp", "sf", "rmapshaper", "UpSetR", "VennDiagram", "grid", "gridExtra", "patchwork", "ggrepel", "lwgeom"))

library(tidyverse)
library(readxl)
library(raster)
```
# Producing the .xyd input file for NDM/VNDM

The Bignonieae Database (Dr. Lohmann's unpublished data) has the columns `NAME1`, `XCOOR`, and `YCOOR` for the species name, longitude, and latitude, respectively. All the functions used in this project assumed that the data frame has these columns. As an illustration, a sample of the database is used to show how the function `ndm_xyd()` produced the xyd input file of NDM/VNDM using the correct format for species occurrences.

The function `ndm_xyd()` produces two files: NDM_DB.xyd, which contains species occurrences in the format .xyd; and the file Spnames_list.txt which contains the list of species and their respective NDM code. The original files of NDM_DB.xyd and Spnames_List.txt can be found in `./data`.

```{r}

# 2. Importing database into R ####

Total_DB <- read_excel("./data/Bignonieae_Database_sample.xlsx") 

# 3. Selecting unique records ####

Unique_DB <- Total_DB %>% distinct(NAME1, YCOOR, XCOOR, .keep_all = TRUE)

Filling decimals to standardize up to 6 decimal digits.

Unique_DB$XCOOR <- format(round(Unique_DB$XCOOR, 6), nsmall = 6)
Unique_DB$YCOOR <- format(round(Unique_DB$YCOOR, 6), nsmall = 6)

# 4. Creating a list of coordinates in the .xyd format ####

ndm_xyd(Unique_DB)

# 5. Loading the list of species and NDM code into a data frame ####

spplist <- ndm_spplist("./data/Spnames_list.txt")

```