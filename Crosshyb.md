## Visualizing cross-hybridization

To visualize cross-hybridization between selected taxa on HITChip (or
other chips), use the following.

By default the groups with no cross-hyb are filtered out for clarity. Rows and columns are ordered by hierarchical clustering. The cross-hyb is shown in percentages, rounded as indicated by the rounding argument. The percentage indicates which fraction of probes for a row taxon overlaps with probes of a column taxon. This is not symmetric if the row and col taxon have a different total number of probes. For details, see help(PlotCrosshyb).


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

# Check cross-hyb between all L1 groups
res <- PlotCrosshyb(tax.level = "L1", rounding = 1, show.plot = FALSE)
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/phylogeny.filtered.tab
```

```r

# Pick the crosshyb table and figure
crosshyb.table <- res$data
p <- res$plot

# Plot the figure
print(p)
```

![plot of chunk chyb](figure/chyb.png) 



### Further examples

Investigate species-species cross-hybridization within the Dialister L2 group


```r
# Pick the phylogeny which was used to summarize probes to species level
phylogeny.info <- GetPhylogeny("HITChip", "filtered")
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/phylogeny.filtered.tab
```

```r

# Select species belonging to Dialister L2 group
mytaxa <- levelmap("Dialister", level.from = "L2", level.to = "species", phylogeny.info = phylogeny.info)[[1]]

# Check cross-hyb between Dialister species
res <- PlotCrosshyb(tax.level = "species", selected.taxa = mytaxa, rounding = 0, 
    phylogeny.info = phylogeny.info)
```

![plot of chunk chyb2](figure/chyb2.png) 

```r

# Check the cross-hyb data as well
head(res$data)
```

```
##                                   Taxon1                 Taxon2 crosshyb
## 1                      Dialister invisus      Dialister invisus     0.00
## 2                 Dialister pneumosintes      Dialister invisus    20.00
## 3 Uncultured bacterium clone Eldhufec089      Dialister invisus   100.00
## 4 Uncultured bacterium clone Eldhufec093      Dialister invisus   100.00
## 5              uncultured bacterium MG10      Dialister invisus     0.00
## 6                      Dialister invisus Dialister pneumosintes    33.33
```


