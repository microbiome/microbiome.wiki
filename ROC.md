### ROC analysis

A basic example of ROC/AUC analysis with simulated random data.


```r
library(microbiome, quietly = TRUE)
```

```
## Attaching package: 'ade4'
```

```
## The following object(s) are masked from 'package:base':
## 
## within
```

```
## Loading required package: rjson
```

```
## Attaching package: 'fastcluster'
```

```
## The following object(s) are masked from 'package:stats':
## 
## hclust
```

```
## Loading required package: infotheo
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
## Attaching package: 'mixOmics'
```

```
## The following object(s) are masked from 'package:ade4':
## 
## nipals, scatterutil.base, scatterutil.eti, scatterutil.grid, s.match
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
## Loading required package: svGUI
```

```
## Loading required package: permute
```

```
## This is vegan 2.0-7
```

```
## Attaching package: 'vegan'
```

```
## The following object(s) are masked from 'package:ade4':
## 
## cca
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
## The following object(s) are masked from 'package:fastcluster':
## 
## hclust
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
## *  Package WGCNA 1.27.1 loaded.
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

```
## The following object(s) are masked from 'package:lattice':
## 
## densityplot
```

```r
data.directory <- system.file("extdata", package = "microbiome")
l2.log.simulated <- read.profiling(level = "L2", data.dir = data.directory, 
    log10 = TRUE)
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/L2-frpa.tab
```

```
## Logarithmizing the data
```

```r

# Get some data
hitchip.matrix <- l2.log.simulated

# Define two random groups for demonstration purpose
g1 <- sample(colnames(hitchip.matrix), 10)
g2 <- setdiff(colnames(hitchip.matrix), g1)

# Compare the two groups with t-test
pvalues <- c()
for (tax in rownames(hitchip.matrix)) {
    pvalues[[tax]] <- t.test(hitchip.matrix[tax, g1], hitchip.matrix[tax, g2])$p.value
}

# Order the taxa based on the p-values
ordered.results <- names(sort(pvalues))

# Assume there are some known true positives (here just randomly picked
# for demonstration)
true.positives <- sample(rownames(hitchip.matrix), 10)

# Overall ROC analysis
res <- roc(ordered.results, true.positives)
print(res)
```

```
## $tpr
##   [1] 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0
##  [18] 0.0 0.0 0.0 0.0 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1
##  [35] 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.2 0.2 0.2 0.2 0.2 0.2 0.2
##  [52] 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2 0.2
##  [69] 0.2 0.3 0.3 0.3 0.4 0.5 0.5 0.6 0.6 0.6 0.6 0.6 0.6 0.6 0.6 0.6 0.6
##  [86] 0.6 0.6 0.6 0.6 0.6 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.7
## [103] 0.7 0.8 0.8 0.8 0.9 0.9 0.9 0.9 0.9 0.9 0.9 0.9 0.9 0.9 0.9 0.9 1.0
## [120] 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0
## 
## $fpr
##   [1] 0.008333 0.016667 0.025000 0.033333 0.041667 0.050000 0.058333
##   [8] 0.066667 0.075000 0.083333 0.091667 0.100000 0.108333 0.116667
##  [15] 0.125000 0.133333 0.141667 0.150000 0.158333 0.166667 0.175000
##  [22] 0.175000 0.183333 0.191667 0.200000 0.208333 0.216667 0.225000
##  [29] 0.233333 0.241667 0.250000 0.258333 0.266667 0.275000 0.283333
##  [36] 0.291667 0.300000 0.308333 0.316667 0.325000 0.333333 0.341667
##  [43] 0.350000 0.358333 0.358333 0.366667 0.375000 0.383333 0.391667
##  [50] 0.400000 0.408333 0.416667 0.425000 0.433333 0.441667 0.450000
##  [57] 0.458333 0.466667 0.475000 0.483333 0.491667 0.500000 0.508333
##  [64] 0.516667 0.525000 0.533333 0.541667 0.550000 0.558333 0.558333
##  [71] 0.566667 0.575000 0.575000 0.575000 0.583333 0.583333 0.591667
##  [78] 0.600000 0.608333 0.616667 0.625000 0.633333 0.641667 0.650000
##  [85] 0.658333 0.666667 0.675000 0.683333 0.691667 0.700000 0.700000
##  [92] 0.708333 0.716667 0.725000 0.733333 0.741667 0.750000 0.758333
##  [99] 0.766667 0.775000 0.783333 0.791667 0.800000 0.800000 0.808333
## [106] 0.816667 0.816667 0.825000 0.833333 0.841667 0.850000 0.858333
## [113] 0.866667 0.875000 0.883333 0.891667 0.900000 0.908333 0.908333
## [120] 0.916667 0.925000 0.933333 0.941667 0.950000 0.958333 0.966667
## [127] 0.975000 0.983333 0.991667 1.000000
```

```r

# Calculate ROC/AUC value
auc <- roc.auc(ordered.results, true.positives)
print(auc)
```

```
## [1] 0.395
```

```r

# Plot ROC curve
roc.plot(ordered.results, true.positives)
```

![plot of chunk roc-example](figure/roc-example.png) 


