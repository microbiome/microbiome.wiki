## Visualization routines

Examples with simulated data. See [read.profiling](reading) to use your own data:

### General-purpose matrix heatmap

<pre><code>library(microbiome)
data("toydata-hitchip") \# get genus.matrix.log10.simulated
tmp <- PlotMatrix(genus.matrix.log10.simulated, type = "twoway")
</pre></code>


### Oligoprofile heatmap

Reproduce and modify the oligo heatmap of the [run.profiling.script](profiling). Plots heatmap of the oligo profiles together with phylotype groups and sample clusters. Reload and plot preprocessed data from the [run.profiling.script](profiling) by using the [read.profiling](reading) function, assuming you have stored the output in directory "datadirectory/". 

<pre><code>library(microbiome)
data("toydata-hitchip") \# oligo.matrix.nolog.simulated
\# Get phylogeny.info
data("phylogeny")  
\# This will store the image in the file: oligoprofileClustering.png
ppcm <- 150
png(filename = "oligoprofileClustering.png", 
     width = max(trunc(ppcm*21), trunc(ppcm*21*ncol(oligo.matrix.nolog.simulated)/70)), 
     height = trunc(ppcm*29.7))
tmp <- PlotPhylochipHeatmap(oligo.matrix.nolog.simulated, phylogeny.info, level = "L1")
dev.off()
</pre></code>


