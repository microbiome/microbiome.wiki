## Visualization routines

Examples with simulated data. See [read.profiling](reading) to use your 
own data:

### General-purpose matrix heatmap


```r
library(microbiome)
```

```
##      Package    LibPath                                        Item      
## [1,] "affydata" "/home/lei/R/x86_64-pc-linux-gnu-library/2.15" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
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

```r

# Load example data
data.directory <- system.file("extdata", package = "microbiome")
L1.log10.simulated <- read.profiling(level = "L1", method = "rpa", data.dir = data.directory, 
    log10 = TRUE)

# Manipulate the data matrix: compare each phylotype to its own mean
# across samples. This will shift the mean of each phylotype to 0
dc <- t(centerData(t(L1.log10.simulated)))

# Visualize the data matrix: values less than average are blue; values
# higher than average are red;
tmp <- PlotMatrix(dc, type = "twoway", mar = c(5, 10, 1, 1))
```

![plot of chunk heatmap-example](figure/heatmap-example.png) 



### Oligoprofile heatmap

Reproduce and modify the oligo heatmap of the [run.profiling.script](profiling). Plots heatmap of the oligo profiles together with phylotype groups and sample clusters. Reload and plot preprocessed data from the [run.profiling.script](profiling) by using the [read.profiling](reading) function, assuming you have stored the output in directory "datadirectory/". Start by reading the data:


```r
# Define data directory (here: simulated data directory)
data.directory <- system.file("extdata", package = "microbiome")

# Read Oligo level data in original domain
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)

# Read Oligo-phylogeny mapping table
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)
```



Finally, store the image in a file (too large to be opened directly in R):


```r
ppcm <- 150
png(filename = "oligoprofileClustering.png", width = max(trunc(ppcm * 21), trunc(ppcm * 
    21 * ncol(oligo.matrix.nolog.simulated)/70)), height = trunc(ppcm * 29.7))
tmp <- PlotPhylochipHeatmap(oligo.matrix.nolog.simulated, phylogeny.info, level = "L1")
dev.off()
```

```
## pdf 
##   2
```





