# Visualization


### Matrix visualization heatmap

<pre><code>
library(microbiome)
data("toydata-hitchip")
tmp <- PlotMatrix(genus.matrix, type = "twoway")
</pre></code>


### Oligo profile heatmap

Produced by the H/M/Pitchip preprocessing script. Plots heatmap of the oligo 
profiles together with phylotype grouping and sample clustering. Reload the 
data to tune visualization parameters:

<pre><code>
library(microbiome)
data("toydata-hitchip") \# get oligo.matrix from toy data
\# oligo.matrix <- read.profiling("datadirectory/", "oligo") # read oligo.matrix
\# oligomap <- read.profiling("datadirectory/", "oligomap")
ppcm <- 150
png(filename = "oligoprofileClustering.png", 
     width = max(trunc(ppcm*21), trunc(ppcm*21*ncol(oligo.matrix)/70)), 
     height = trunc(ppcm*29.7))
tmp <- PlotPhylochipHeatmap(oligo.matrix, oligomap)
dev.off()
</pre></code>


### Data projections

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes; see ?project.data for details):  

<pre><code>
library(microbiome)
data("toydata-hitchip")
proj <- project.data(genus.matrix, type = "MDS.nonmetric")
</pre></code>


## Clustering

[Hierarchical clustering](clustering)  


## Utility functions

* theme_bottom_border: ggplot2 theme

