### Matrix visualization

Matrix heatmaps:

<pre><code>
library(microbiome)
data("toydata-hitchip")
tmp <- PlotMatrix(genus.matrix, type = "twoway")
</pre></code>

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes):

* project.data

### Heatmap for oligo profiles

Produced by the H/M/Pitchip preprocessing script. Plots heatmap of the oligo profiles together with phylotype grouping and sample clustering. Reload the data to tune visualization parameters:

<pre><code>
library(microbiome)
oligodata <- read.profiling("datadirectory/", "oligo")
phylogeny <- read.profiling("datadirectory/", "phylogeny")
png(filename = "oligoprofileClustering.png", width = max(trunc(ppcm*21), 
      trunc(ppcm*21*ncol(oligodata)/70)), height = trunc(ppcm*29.7))     
tmp <- PlotPhylochipHeatmap(oligodata, phylogeny)
dev.off()
</pre></code>