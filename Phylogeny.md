### Phylogeny

Enrichment of higher phylogenetic levels among given phylotype list.
Examples with simulated data. See [read.profiling](reading) to use 
your own data files:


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
## Loading required package: netresponse
```

```
## Loading required package: dmt
```

```
## Loading required package: mvtnorm
```

```
## Loading required package: Matrix
```

```
## dmt Copyright (C) 2008-2011 Leo Lahti and Olli-Pekka Huovilainen. This
## program comes with ABSOLUTELY NO WARRANTY. This is free software, and you
## are welcome to redistribute it under the FreeBSD license.
```

```
## Attaching package: 'dmt'
```

```
## The following object(s) are masked from 'package:mixOmics':
## 
## plotVar
```

```
## Loading required package: graph
```

```
## Attaching package: 'graph'
```

```
## The following object(s) are masked from 'package:igraph0':
## 
## degree
```

```
## Loading required package: mclust
```

```
## Package 'mclust' version 4.0
```

```
## Attaching package: 'mclust'
```

```
## The following object(s) are masked from 'package:mixOmics':
## 
## map, unmap
```

```
## Loading required package: parallel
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
## Loading required package: RColorBrewer
```

```
## Loading required package: reshape
```

```
## Loading required package: plyr
```

```
## Attaching package: 'plyr'
```

```
## The following object(s) are masked from 'package:graph':
## 
## join
```

```
## The following object(s) are masked from 'package:fields':
## 
## ozone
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
## The following object(s) are masked from 'package:Matrix':
## 
## expand
```

```
## Loading required package: Rgraphviz
```

```
## netresponse Copyright (C) 2008-2012 Leo Lahti. This program comes with
## ABSOLUTELY NO WARRANTY. This is free software, and you are welcome to
## redistribute it under GNU GPL >=2, see the licensing terms for details.
```

```
## Attaching package: 'netresponse'
```

```
## The following object(s) are masked from 'package:dmt':
## 
## centerData
```

```
## Loading required package: nlme
```

```
## Loading required package: outliers
```

```
## Loading required package: preprocessCore
```

```
## Loading required package: reshape2
```

```
## Attaching package: 'reshape2'
```

```
## The following object(s) are masked from 'package:reshape':
## 
## colsplit, melt, recast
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
## This is vegan 2.0-5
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
## The following object(s) are masked from 'package:plyr':
## 
## is.discrete, summarize
```

```
## The following object(s) are masked from 'package:gdata':
## 
## combine
```

```
## The following object(s) are masked from 'package:fields':
## 
## describe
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
## The following object(s) are masked from 'package:base':
## 
## format.pval, round.POSIXt, trunc.POSIXt, units
```

```
## Loading required package: cluster
```

```
## ==========================================================================
## *
## *  Package WGCNA 1.23.1 loaded.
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
## The following object(s) are masked from 'package:netresponse':
## 
## centerData
```

```
## The following object(s) are masked from 'package:plyr':
## 
## count
```

```
## The following object(s) are masked from 'package:dmt':
## 
## centerData
```

```r

# Load phylogeny.info, from the output directory
data.directory <- system.file("extdata", package = "microbiome")
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)

# Alternative way to read phylogeny.info
phylogeny.info <- GetPhylogeny("HITChip")

# Find species that correspond to L2 Atopobium group Change the options to
# have mapping between different taxonomic levels
levelmap("Atopobium", level.from = "L2", level.to = "species", phylogeny.info = phylogeny.info)
```

```
## $Atopobium
## [1] "Atopobium minutum"  "Atopobium parvulum"
```

```r

# Generate random list of 10 species (random list -> most likely no
# enrichments)
mylist <- sample(phylogeny.info$species, 10)

# Calculate enrichments among the L1 groups for the species list Keep only
# enrichments that are significant at 0.05 fdr-adjusted level
enr <- Phylogeneticenrichments(mylist, phylogeny.info, origlevel = "species", 
    maplevel = "L1", onlyEnriched = T, p.th = 0.05)

# No significant findings in the simulated data set
print(enr$pval.adj)
```

```
## NULL
```




### Miscellaneous

Map phylotypes between hierarchy levels:


```r
m <- levelmap(phylotypes = NULL, level.from = "species", level.to = "L2", phylogeny.info)
```


