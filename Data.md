## Description of data formats

This page shows how to define data matrices within R. To read data from files, see [this page](reading).


### Sample metadata

If you provide sample metadata in the standard format described below, you will have easier access to many [analysis tools](analysis). Sample metadata can be defined provided as data.frame, as in the simulated example:


```r
# Load the package
library(microbiome)
```

```
## Loading required package: affy
```

```
## Loading required package: BiocGenerics
```

```
## Attaching package: 'BiocGenerics'
```

```
## The following object(s) are masked from 'package:stats':
## 
## xtabs
```

```
## The following object(s) are masked from 'package:base':
## 
## anyDuplicated, cbind, colnames, duplicated, eval, Filter, Find, get,
## intersect, lapply, Map, mapply, mget, order, paste, pmax, pmax.int, pmin,
## pmin.int, Position, rbind, Reduce, rep.int, rownames, sapply, setdiff,
## table, tapply, union, unique
```

```
## Loading required package: Biobase
```

```
## Welcome to Bioconductor
## 
## Vignettes contain introductory material; view with 'browseVignettes()'. To
## cite Bioconductor, see 'citation("Biobase")', and for packages
## 'citation("pkgname")'.
```

```
## Loading required package: brew
```

```
## Loading required package: DBI
```

```
## Loading required package: fields
```

```
## Loading required package: spam
```

```
## Spam version 0.29-2 (2012-08-17) is loaded. Type 'help( Spam)' or 'demo(
## spam)' for a short introduction and overview of this package. Help for
## individual functions is also obtained by adding the suffix '.spam' to the
## function name, e.g. 'help( chol.spam)'.
```

```
## Attaching package: 'spam'
```

```
## The following object(s) are masked from 'package:base':
## 
## backsolve, forwardsolve
```

```
## Loading required package: ggplot2
```

```
## Loading required package: gplots
```

```
## Loading required package: gtools
```

```
## Loading required package: gdata
```

```
## gdata: read.xls support for 'XLS' (Excel 97-2004) files ENABLED.
```

```
## 
```

```
## gdata: read.xls support for 'XLSX' (Excel 2007+) files ENABLED.
```

```
## Attaching package: 'gdata'
```

```
## The following object(s) are masked from 'package:Biobase':
## 
## combine
```

```
## The following object(s) are masked from 'package:BiocGenerics':
## 
## combine
```

```
## The following object(s) are masked from 'package:stats':
## 
## nobs
```

```
## The following object(s) are masked from 'package:utils':
## 
## object.size
```

```
## Loading required package: caTools
```

```
## Loading required package: bitops
```

```
## Loading required package: grid
```

```
## Loading required package: KernSmooth
```

```
## KernSmooth 2.23 loaded Copyright M. P. Wand 1997-2009
```

```
## Loading required package: MASS
```

```
## Attaching package: 'gplots'
```

```
## The following object(s) are masked from 'package:stats':
## 
## lowess
```

```
## Loading required package: limma
```

```
## Loading required package: mixOmics
```

```
## Loading required package: igraph0
```

```
## Loading required package: rgl
```

```
## Loading required package: lattice
```

```
## Loading required package: pheatmap
```

```
## Loading required package: nlme
```

```
## Loading required package: NMF
```

```
## Attaching package: 'NMF'
```

```
## The following object(s) are masked from 'package:nlme':
## 
## coef<-
```

```
## The following object(s) are masked from 'package:igraph0':
## 
## clusters
```

```
## Loading required package: outliers
```

```
## Loading required package: plyr
```

```
## Attaching package: 'plyr'
```

```
## The following object(s) are masked from 'package:fields':
## 
## ozone
```

```
## Loading required package: preprocessCore
```

```
## Loading required package: qvalue
```

```
## Loading Tcl/Tk interface ...
```

```
## done
```

```
## Attaching package: 'qvalue'
```

```
## The following object(s) are masked from 'package:ggplot2':
## 
## qplot
```

```
## Loading required package: reshape
```

```
## Attaching package: 'reshape'
```

```
## The following object(s) are masked from 'package:plyr':
## 
## rename, round_any
```

```
## Loading required package: R2HTML
```

```
## Loading required package: RPA
```

```
## Loading required package: affydata
```

```
##      Package    LibPath                                        Item      
## [1,] "affydata" "/home/lei/R/x86_64-pc-linux-gnu-library/2.15" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
```

```
## Loading required package: parallel
```

```
## RPA Copyright (C) 2008-2012 Leo Lahti.
## 
## This program comes with ABSOLUTELY NO WARRANTY.
## 
## This is free software, and you are welcome to redistribute it under the
## FreeBSD open source license.
```

```
## Loading required package: svDialogs
```

```
## Loading required package: svGUI
```

```
## Loading required package: svMisc
```

```
## Attaching package: 'svMisc'
```

```
## The following object(s) are masked from 'package:gdata':
## 
## Args
```

```
## Loading required package: tcltk
```

```
## Attaching package: 'svDialogs'
```

```
## The following object(s) are masked from 'package:spam':
## 
## display
```

```
## Loading required package: vegan
```

```
## Loading required package: permute
```

```
## Attaching package: 'permute'
```

```
## The following object(s) are masked from 'package:gtools':
## 
## permute
```

```
## This is vegan 2.0-4
```

```
## Attaching package: 'vegan'
```

```
## The following object(s) are masked from 'package:outliers':
## 
## scores
```

```
## microbiome R package (microbiome.github.com) Copyright (C) 2011-2012 Gut
## Group (University of Helsinki, Finland) and Molecular Ecology Group
## (Wageningen University, Netherlands). Contact: Leo Lahti and Jarkko
## Salojärvi <microbiome-admin@googlegroups.com> This program comes with
## ABSOLUTELY NO WARRANTY. This is free software, and you are welcome to
## redistribute it under the FreeBSD open source license.
```

```
## Attaching package: 'microbiome'
```

```
## The following object(s) are masked from 'package:vegan':
## 
## diversity
```

```
## The following object(s) are masked from 'package:plyr':
## 
## count
```

```r

# Define file path for the simulated data (replace this with your own)
data.directory <- system.file("extdata/", package = "microbiome")
metadata.example.file <- paste(data.directory, "/metadata.tab", sep = "")

# Read simulated metadata
metadata.simulated <- read.csv(metadata.example.file, sep = "\t", as.is = TRUE)

# Check the first metadata entries
print(head(metadata.simulated))
```

```
##   sampleID time   age   bmi   subjectID   group gender      diet
## 1 Sample-1    1 85.84 32.29 subjectID-1 group-3      M Beverages
## 2 Sample-2    2 94.63 23.11 subjectID-2 group-1      M Beverages
## 3 Sample-3    3 99.95 36.19 subjectID-3 group-1      F   Carrots
## 4 Sample-4    4 20.31 31.64 subjectID-4 group-3      M   Carrots
## 5 Sample-5    1 23.24 28.47 subjectID-1 group-2      F  Apricots
## 6 Sample-6    2 58.36 28.22 subjectID-2 group-1      F  Apricots
```



The metadata needs to contain the following fields: sampleID, subjectID, group, and time. Additional fields, such as age, gender, diet, etc. can be included. To create your own metadata, define the data.frame. Here we show an example with the simulated data:



```r
# Define data directory where the files can be found
data.directory <- system.file("extdata/", package = "microbiome")

# Read logarithmized L2-nmf data (phylotypes vs. samples):
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "nmf", 
    data.dir = data.directory, log10 = TRUE)

# Determine sample size
N <- ncol(genus.matrix.log10.simulated)

# Create some random sample information for the metadata
metadata.simulated <- data.frame(list(sampleID = colnames(oligo.matrix.nolog.simulated), 
    subjectID = paste("subjectID", rep(1:4, 5)), group = sample(paste("group", 
        rep(1:4, 5))), time = paste("group", rep(1:4, 5)), age = runif(N, 0, 
        100), gender = sample(c("M", "F"), N, replace = TRUE), diet = sample(c("Apricots", 
        "Beverages", "Carrots"), N, replace = TRUE)))
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'colnames': Error: object 'oligo.matrix.nolog.simulated' not
## found
```



We can also add functions to read metadata directly from a text file. Kindly provide an example data set, and we can work it out..

### Generating simulated data

The simulated data for the package is generated into a given output directory as follows:


```r
library(microbiome)
output.dir <- GenerateSimulatedData(output.dir = ".")
```



The simulated data files are available as part of this package. Check the simulated data directory as follows:


```r
print(system.file("extdata/", package = "microbiome"))
```

```
## [1] "/home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/"
```

