# Wilcoxon test

Examples on comparing two sample groups based on simulated data. 
See [read.profiling](reading) to use your own data files:


### Graphical user interface 

Compare two sample groups and return adjusted p-values for each phylotype. This test uses unpaired Wilcoxon test with BH correction. For more options, see the command line version below.



```r
# Load the package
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
## RPA Copyright (C) 2008-2013 Leo Lahti.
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
## *  Package WGCNA 1.25.2 loaded.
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

# Load simulated data
data.directory <- system.file("extdata", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/L2-rpa.tab
```

```
## Logarithmizing the data
```




```r
# Calculate Wilcoxon test without p-value correction
pval.raw <- check.wilcoxon(genus.matrix.log10.simulated, p.adjust.method = NULL)

# Calculate Wilcoxon test with BH p-value correction for genus.matrix
pval <- check.wilcoxon(genus.matrix.log10.simulated, p.adjust.method = "BH")
```



```r
# Same, but click your way to the file through GUI
pval <- check.wilcoxon(fnam = NULL, p.adjust.method = "BH")
```



```r
# Same, but specify file in function arguments
data.directory <- system.file("extdata", package = "microbiome")
my.file <- paste(data.directory, "L2-nmf.tab", sep = "/")
pval <- check.wilcoxon(fnam = my.file, p.adjust.method = "BH")
```



### Command line examples

More flexibility and further options are available through command line. Modify the function arguments as needed:


```r
# Specify the groups (for paired test: check that the paired values are in
# the same order in both groups)
groups <- list()
groups[["group1"]] <- colnames(genus.matrix.log10.simulated)[1:3]
groups[["group2"]] <- colnames(genus.matrix.log10.simulated)[4:6]

# Alternatively, read metadata from file. See
# https://github.com/microbiome/microbiome/wiki/reading for details groups
# <- lapply(split(metadata.simulated, metadata.simulated$group), function
# (x) {as.character(x$sampleID)})

# Run Wilcoxon test for each phylotype between groups 1 and 2 (paired:
# TRUE/FALSE)
group1 <- groups[[1]]  # NOTE: group is list of indices or names for elements
group2 <- groups[[2]]
pval <- apply(genus.matrix.log10.simulated, 1, function(x) {
    wilcox.test(x[group1], x[group2], paired = FALSE)$p.value
})

# Split the data in two matrices and perform comparison row-wise:
mat1 <- genus.matrix.log10.simulated[, group1]
mat2 <- genus.matrix.log10.simulated[, group2]
pval <- sapply(rownames(mat1), function(nam) {
    wilcox.test(as.numeric(mat1[nam, ]), as.numeric(mat2[nam, ]), paired = FALSE)$p.value
})

# Get false discovery rates (FDR); see help(p.adjust) for further options;
# defaults to Benjamini-Hochberg fdr
pval.adj <- p.adjust(pval, method = "fdr")

# Sort phylotypes by p-values
o <- order(pval)

# Arrange ordered results into table
tab <- cbind(p.value = pval[o], FDR = pval.adj[o])
```



```r
# Investigate the results
head(tab)
```

```
##                                   p.value    FDR
## Akkermansia                           0.1 0.4643
## Alcaligenes faecalis et rel.          0.1 0.4643
## Anaerotruncus colihominis et rel.     0.1 0.4643
## Aquabacterium                         0.1 0.4643
## Bacteroides intestinalis et rel.      0.1 0.4643
## Bacteroides splachnicus et rel.       0.1 0.4643
```


