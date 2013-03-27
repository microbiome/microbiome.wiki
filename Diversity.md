### Calculate diversity indices

Alternative ways to estimate diversity, richness, and evenness for the samples (NOTE: oligo.matrix must be in absolute scale, not log10!). Examples with simulated data. See [read.profiling](reading) to use your own data files:


```r
library(microbiome)
```

```
## Loading required package: ggplot2
```

```
## Loading required package: MASS
```

```
## Loading required package: minet
```

```
## Loading required package: infotheo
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
## Loading required package: plyr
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
## Loading required package: reshape2
```

```
## Loading required package: RPA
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
## RPA Copyright (C) 2008-2013 Leo Lahti. This program comes with ABSOLUTELY
## NO WARRANTY. This is free software, and you are welcome to redistribute it
## under the FreeBSD open source license.
```

```
## Loading required package: svDialogs
```

```
## Loading required package: svGUI
```

```
## Loading required package: vegan
```

```
## Loading required package: permute
```

```
## This is vegan 2.0-6
```

```
## Loading required package: WGCNA
```

```
## Loading required package: impute
```

```
## Loading required package: dynamicTreeCut
```

```
## Loading required package: flashClust
```

```
## Attaching package: 'flashClust'
```

```
## The following object(s) are masked from 'package:stats':
## 
## hclust
```

```
## Loading required package: Hmisc
```

```
## Loading required package: survival
```

```
## Loading required package: splines
```

```
## Hmisc library by Frank E Harrell Jr
## 
## Type library(help='Hmisc'), ?Overview, or ?Hmisc.Overview') to see overall
## documentation.
## 
## NOTE:Hmisc no longer redefines [.factor to drop unused levels when
## subsetting.  To get the old behavior of Hmisc type dropUnusedLevels().
```

```
## Attaching package: 'Hmisc'
```

```
## The following object(s) are masked from 'package:survival':
## 
## untangle.specials
```

```
## The following object(s) are masked from 'package:Biobase':
## 
## combine, contents
```

```
## The following object(s) are masked from 'package:BiocGenerics':
## 
## combine
```

```
## The following object(s) are masked from 'package:plyr':
## 
## is.discrete, summarize
```

```
## The following object(s) are masked from 'package:base':
## 
## format.pval, round.POSIXt, trunc.POSIXt, units
```

```
## Loading required package: cluster
```

```
## Loading required package: reshape
```

```
## Attaching package: 'reshape'
```

```
## The following object(s) are masked from 'package:reshape2':
## 
## colsplit, melt, recast
```

```
## The following object(s) are masked from 'package:plyr':
## 
## rename, round_any
```

```
## Loading required package: foreach
```

```
## foreach: simple, scalable parallel programming from Revolution Analytics
## Use Revolution R for scalability, fault tolerance and more.
## http://www.revolutionanalytics.com
```

```
## Loading required package: doParallel
```

```
## Loading required package: iterators
```

```
## ==========================================================================
## *
## *  Package WGCNA 1.26 loaded.
## *
## *    Important note: It appears that your system supports multi-threading,
## *    but it is not enabled within WGCNA in R. 
## *    To allow multi-threading within WGCNA with all available cores, use 
## *
## *          allowWGCNAThreads()
## *
## *    within R. Use disableWGCNAThreads() to disable threading if necessary.
## *    Alternatively, set the following environment variable on your system:
## *
## *          ALLOW_WGCNA_THREADS=<number_of_processors>
## *
## *    for example 
## *
## *          ALLOW_WGCNA_THREADS=12
## *
## *    To set the environment variable in linux bash shell, type 
## *
## *           export ALLOW_WGCNA_THREADS=12
## *
## *     before running R. Other operating systems or shells will
## *     have a similar command to achieve the same aim.
## *
## ==========================================================================
```

```
## Attaching package: 'WGCNA'
```

```
## The following object(s) are masked from 'package:qvalue':
## 
## qvalue
```

```
## The following object(s) are masked from 'package:stats':
## 
## cor
```

```
## microbiome R package (microbiome.github.com) Copyright (C) 2011-2012 Gut
## Group (University of Helsinki, Finland) and Molecular Ecology Group
## (Wageningen University, Netherlands). Contact: Leo Lahti and Jarkko
## Salojarvi <microbiome-admin@googlegroups.com> This program comes with
## ABSOLUTELY NO WARRANTY. This is free software, and you are welcome to
## redistribute it under the FreeBSD open source license.
```

```
## Attaching package: 'microbiome'
```

```
## The following object(s) are masked from 'package:Hmisc':
## 
## impute
```

```
## The following object(s) are masked from 'package:vegan':
## 
## diversity
```

```r
data.directory <- system.file("extdata", package = "microbiome")
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/oligoprofile.tab
```

```r

# NOTE: use absolute-scale data for diversity calculations (no logarithm!)
my.data <- oligo.matrix.nolog.simulated

# This will return a samples x indices table with richness, evenness and
# diversity collected in one table
diversity.table <- estimate.diversity(my.data, diversity.index = "shannon")

# Estimate richness, evenness, and diversity separately
di <- diversity(my.data, diversity.index = "shannon")
ri <- richness(my.data, det.th = NULL)
ev <- evenness(my.data, det.th = NULL)
```



### Diversity boxplot

Produce diversity boxplot for your selected sample groups. NOTE: colors and sample groups are specified before function call. To tune y-axis limits, use 'ylim' argument. For other options, see help(diversity.boxplot).


```r
# Define sample groups Alternatively, read metadata from file. See
# https://github.com/microbiome/microbiome/wiki/reading for details
# sample.groups <- metadata.simulated$group
sample.groups <- list()
sample.groups$Group1 <- colnames(my.data)[1:3]
sample.groups$Group2 <- colnames(my.data)[4:6]

# Plot diversity boxplots
res <- diversity.boxplot(my.data, sample.groups, diversity.index = "shannon")
```

![plot of chunk diversity-example2](figure/diversity-example2.png) 

```r

# The function also returns the sample groups and diversity values used
# for the plot
sample.groups <- res$sample.groups
diversity.table <- res$diversity.table
```


Writing diversity table into file:


```r
output.dir <- "./"
write.table(diversity.table, file = paste(output.dir, "/DiversityTable.tab", 
    sep = ""), sep = "\t")
```



### Phylotype-specific diversity tables

Retrieve phylotypes x samples table which presents diversity within each higher-level taxonomic category for each sample.


```r
library(microbiome)

# Read oligo-level data
data.directory <- system.file("extdata", package = "microbiome")
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/oligoprofile.tab
```

```r

# Read mappings between taxonomic levels
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)
```

```
## Reading Diversity.Rmd
```

```r

# Produce phylotypes vs. samples diversity table
divtab <- diversity.table(oligo.matrix.nolog.simulated, phylogeny.info, level.from = "L1", 
    level.to = "oligo", diversity.index = "shannon")
```

```
## Error: Provide input data matrix that corresponds to the target level ie.
## level.to argument!
```


### Estimating relative abundancies


```r
# NOTE: estimate relative abundancies for phylotypes based on
# absolute-scale data for diversity calculations (no logarithm!)
rel <- relative.abundance(my.data, det.th = NULL)
```

```
## Warning: Applying detection threshold at 0.8 quantile: 232.026771597465
```



### Abundance table

Calculate abundancies: discretize matrix to form abundancy table of form j, nj where j is number of counts and nj is number of phylotypes with the corresponding counts. This format is often required by richness estimation:


```r
abu <- make.abundancy.table(log10(oligo.matrix.nolog.simulated), det.th = 0, 
    discretization.resolution = 1)
```

