## Load simulated example data 

The ready-made example data contains the following elements to test the examples: 
 * sample metadata: metadata.simulated
 * oligo-level data matrix: oligo.matrix.nolog.simulated
 * L2 data matrix: genus.matrix.log10.simulated

The files are located through the microbiome package. The examples below show how to read these example files. To use your own files, just replace the file paths accordingly.


## Read metadata from file

An easy way to provide sample metadata is to create a tab-separated 
metadata file. You can create the file in Excel, for instance, then export 
to tab-separated csv format. If you wish to benefit from ready-made analysis tools, you should use standard field names that the tools can recognize. The standard (and self-explanatory) field names include 'sampleID', 'time', 'subjectID', 'group', 'gender', 'diet', 'age'. In addition, you can include further fields and name them freely. See this [example file](https://raw.github.com/microbiome/microbiome/master/inst/extdatametadata.tab). 

The example metadata file can be read from the microbiome package with:


```r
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

# Path to example data. You can replace this with your own directory.
data.directory <- system.file("extdata", package = "microbiome")
metadata.example.file <- paste(data.directory, "/metadata.tab", sep = "")

# Read the file
metadata.simulated <- read.csv(metadata.example.file, sep = "\t", as.is = TRUE)
```



## Read data from the profiling script output

The following examples show how to read preprocessed H/M/PitChip data
from [run.profiling.script](profiling) output directory into R.  The
examples assume that you have produced the
'data.directory' output directory on the shared MySQL
database computer using [run.profiling.script](profiling). Copy this
output directory on your own computer to carry out [further
analysis](analysis). The examples below demonstrate how to read
preprocessed data from the data directory.

Pay attention to logarithmized data. Some methods require data in the
original scale, some in log10 domain. Erroneous choices can lead to
misleading interpretations. The appropriate function help pages help
with the correct choices.



```r
# Load the package
library(microbiome)

# Same but specify the data on command line.  Replace the data.directory
# with the directory where your own data is stored.
data.directory <- system.file("extdata", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Logarithmizing the data
```

```r

# Oligo level data in original domain: specifying the data directory on
# command line
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)

# Oligo-phylogeny mapping table
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)
```


### Read data through GUI


```r
# Read your desired data file using the GUI
genus.matrix.log10 <- read.profiling(log10 = TRUE)
```



### Read data from the old profiling script versions


```r
# Load the package
library(microbiome)

# Read L2 sum in log10
L2.log10 <- read.profiling(level = "L2", method = "sum", data.dir = "data.directory/", 
    log10 = TRUE)

# Read species ave in log10
L2.log10 <- read.profiling(level = "species", method = "ave", data.dir = "data.directory/", 
    log10 = TRUE)

# Oligo level data in original domain
oligo.nolog <- read.profiling(level = "oligo", data.dir = "data.directory/", 
    log10 = FALSE)
```






