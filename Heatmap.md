## Visualization routines

Examples with simulated data. See [read.profiling](reading) to use your own data:

### General-purpose matrix heatmap

<pre><code>library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", data.dir = data.directory, log10 = TRUE)  
tmp <- PlotMatrix(genus.matrix.log10.simulated, type = "twoway")
</pre></code>


### Oligoprofile heatmap

Reproduce and modify the oligo heatmap of the [run.profiling.script](profiling). Plots heatmap of the oligo profiles together with phylotype groups and sample clusters. Reload and plot preprocessed data from the [run.profiling.script](profiling) by using the [read.profiling](reading) function, assuming you have stored the output in directory "datadirectory/". 

<pre><code>library(microbiome)
\# Define data directory (here: simulated data directory)
data.directory <- system.file("extdata/", package = "microbiome")
\# Oligo level data in original domain: specifying the data directory on command line
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, log10 = FALSE)  
\# Oligo-phylogeny mapping table
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)
\# This will store the image in the file: oligoprofileClustering.png
ppcm <- 150
png(filename = "oligoprofileClustering.png", 
     width = max(trunc(ppcm*21), trunc(ppcm*21*ncol(oligo.matrix.nolog.simulated)/70)), 
     height = trunc(ppcm*29.7))
tmp <- PlotPhylochipHeatmap(oligo.matrix.nolog.simulated, phylogeny.info, level = "L1")
dev.off()
</pre></code>

