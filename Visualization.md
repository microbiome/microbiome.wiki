# Visualization

### Matrix visualization

Matrix heatmaps:

<pre><code>
library(microbiome)
data("toydata-hitchip")
tmp <- PlotMatrix(genus.matrix, type = "twoway")
</pre></code>

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes; see ?project.data for details):  

<pre><code>
library(microbiome)
data("toydata-hitchip")
proj <- project.data(genus.matrix, type = "MDS")
</pre></code>

### Heatmap for oligo profiles

Produced by the H/M/Pitchip preprocessing script. Plots heatmap of the oligo 
profiles together with phylotype grouping and sample clustering. Reload the 
data to tune visualization parameters:

<pre><code>
library(microbiome)
data("toydata-hitchip") # get oligo.matrix from toy data
# oligo.matrix <- read.profiling("datadirectory/", "oligo") # read oligo.matrix
phylogeny <- read.profiling("datadirectory/", "phylogeny")
ppcm <- 150
png(filename = "oligoprofileClustering.png", 
     width = max(trunc(ppcm*21), trunc(ppcm*21*ncol(oligodata)/70)), 
     height = trunc(ppcm*29.7))
tmp <- PlotPhylochipHeatmap(oligo.matrix, phylogeny)
dev.off()
</pre></code>


### Hierarchical clustering

Calculate and visualize hierarchical clustering:

<pre><code>
library(microbiome)
oligodata <- read.profiling("datadirectory/", "oligo")
hc <- calculate.hclust(oligodata, hclust.method = "complete", metric = "correlation")

png("hclust.log10.png")
plot(hc$log10, hang=-1, main = "Hierarchical clustering (log scale)")
dev.off()

png("hclust.abs.png")
plot(hc$raw, hang=-1, main = "Hierarchical clustering (absolute scale)")
dev.off()
</pre></code>


## Utility functions:

* theme_bottom_border: ggplot2 theme

