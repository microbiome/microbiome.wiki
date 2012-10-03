## Visualization routines

Examples with simulated data. See [read.profiling](reading) to use your own data:

### General-purpose matrix heatmap

```{r example, fig.width=8, fig.height=8}
library(microbiome)

# Load example data
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", data.dir = data.directory, log10 = TRUE)  

# Visualize the data matrix
tmp <- PlotMatrix(genus.matrix.log10.simulated, type = "twoway")
```

### Oligoprofile heatmap

Reproduce and modify the oligo heatmap of the [run.profiling.script](profiling). Plots heatmap of the oligo profiles together with phylotype groups and sample clusters. Reload and plot preprocessed data from the [run.profiling.script](profiling) by using the [read.profiling](reading) function, assuming you have stored the output in directory "datadirectory/". Start by reading the data:

```{r example2}
# Define data directory (here: simulated data directory)
data.directory <- system.file("extdata/", package = "microbiome")

# Read Oligo level data in original domain
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", 
			              data.dir = data.directory, log10 = FALSE)

# Read Oligo-phylogeny mapping table
phylogeny.info <- read.profiling(level = "phylogeny.info", 
	       	  		       data.dir = data.directory)
```


Finally, store the image in a file:

```{r example3}
ppcm <- 150
png(filename = "oligoprofileClustering.png", 
     width = max(trunc(ppcm*21), 
                 trunc(ppcm*21*ncol(oligo.matrix.nolog.simulated)/70)), 
     height = trunc(ppcm*29.7))
tmp <- PlotPhylochipHeatmap(oligo.matrix.nolog.simulated, 
				phylogeny.info, level = "L1")
dev.off()
```


```{r example4, fig.width=8, fig.height=8}
tmp <- PlotPhylochipHeatmap(oligo.matrix.nolog.simulated, 
				phylogeny.info, level = "L1")
```


