Carry out the following steps to install the R package/s to extract
and analyze HITChip data. Note that admin rights may be required to
complete the installation, and the data is protected by password/IP
combinations. Kindly report any problems to [developers](Contact).

### Install R

  1. Install [R](http://www.r-project.org/) (NOTE: >=R-2.15.1 is required!)
  1. Consider installing [RStudio](http://rstudio.org); a high-quality graphical user interface to R
  1. If you use Windows, install also [RTools](http://cran.r-project.org/bin/windows/Rtools/) (version 216 for R-2.15.2, or version 215 for R-2.15.1; if not already in your system; WUR currently has 215)

### Install dependent packages

Open R. Then Install dependencies from the Tools panel, or run the following commands:


```r
source("http://www.bioconductor.org/biocLite.R")
biocLite(c("affy", "DBI", "ggplot2", "MASS", "methods", "minet", "mixOmics", 
    "multicore", "plyr", "qvalue", "reshape2", "RPA", "svDialogs", "vegan", 
    "WGCNA", "preprocessCore", "RMySQL", "tcltk", "ggplot2", "qvalue"))
```

```
## 
## The downloaded source packages are in
## 	'/tmp/RtmpngFPzz/downloaded_packages'
```


If some of these installations fail, ensure from the tools panel that
you have access to CRAN, Bioconductor and RForge repositories, then
return to previous step.  If you cannot install some of these
packages, you can still try installing the microbiome/HITChipDB
packages but some functionality therein may not work.


### Install microbiome package

The microbiome package contains general data analysis routines. Install the package with the following installation commands in R:


```r
install.packages("devtools")  # Install the devtools package
```

```
## --- Please select a CRAN mirror for use in this session ---
## 
## The downloaded source packages are in
## 	'/tmp/RtmpngFPzz/downloaded_packages'
```

```r
library(devtools)  # Load the devtools package
install_github(repo = "microbiome", username = "microbiome")  # Install the package
# Test installation by loading the microbiome package in R
library("microbiome")
```


Try out [examples](analysis)!


## Install HITChipDB package

The HITChipDB package contains routines to fetch and preprocess HITChip (or MIT/PITChip) data from the MySQL database. Install the package with the following installation commands in R:


```r
install.packages("devtools")  # Install the devtools package
```

```
## 
## The downloaded source packages are in
## 	'/tmp/RtmpngFPzz/downloaded_packages'
```

```r
library(devtools)  # Load the devtools package
install_github(repo = "HITChipDB", username = "microbiome")  # Install the package
# Test installation by loading the microbiome package in R
library("HITChipDB")
```


Try out [examples](analysis)!

