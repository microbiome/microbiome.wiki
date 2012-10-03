## Visualization routines

Examples with simulated data. See [read.profiling](reading) to use your own data:

### General-purpose matrix heatmap


```r
library(microbiome)

# Load example data
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)

# Manipulate the data matrix: compare each phylotype to its own mean
# across samples. This will shift the mean of each phylotype to 0
dc <- t(centerData(t(genus.matrix.log10.simulated)))

# Visualize the data matrix: values less than average are blue; values
# higher than average are red;
tmp <- PlotMatrix(genus.matrix.log10.simulated, type = "twoway")
```

![plot of chunk example](figure/example.png) 


### Oligoprofile heatmap

Reproduce and modify the oligo heatmap of the [run.profiling.script](profiling). Plots heatmap of the oligo profiles together with phylotype groups and sample clusters. Reload and plot preprocessed data from the [run.profiling.script](profiling) by using the [read.profiling](reading) function, assuming you have stored the output in directory "datadirectory/". Start by reading the data:


```r
# Define data directory (here: simulated data directory)
data.directory <- system.file("extdata/", package = "microbiome")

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





