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
proj <- project.data(genus.matrix, type = "MDS.nonmetric")
</pre></code>

### Heatmap for oligo profiles

Produced by the H/M/Pitchip preprocessing script. Plots heatmap of the oligo 
profiles together with phylotype grouping and sample clustering. Reload the 
data to tune visualization parameters:

<pre><code>
library(microbiome)
data("toydata-hitchip") # get oligo.matrix from toy data
# oligo.matrix <- read.profiling("datadirectory/", "oligo") # read oligo.matrix
# phylogeny <- read.profiling("datadirectory/", "phylogeny")
ppcm <- 150
png(filename = "oligoprofileClustering.png", 
     width = max(trunc(ppcm*21), trunc(ppcm*21*ncol(oligo.matrix)/70)), 
     height = trunc(ppcm*29.7))
tmp <- PlotPhylochipHeatmap(oligo.matrix, phylogeny)
dev.off()
</pre></code>


### Hierarchical clustering

Calculate and visualize hierarchical clustering:

<pre><code>
library(microbiome)
data("toydata-hitchip") # get oligo.matrix from toy data
# oligo.matrix <- read.profiling("datadirectory/", "oligo") # read oligo data matrix (abs. scale)

png("hclust.abs.png")
hc <- calculate.hclust(oligo.matrix, hclust.method = "complete", metric = "correlation")
plot(hc, hang=-1, main = "Hierarchical clustering (absolute scale)")
dev.off()

png("hclust.log10.png")
hc <- calculate.hclust(log10(oligo.matrix), hclust.method = "complete", metric = "correlation")
plot(hc, hang=-1, main = "Hierarchical clustering (log scale)")
dev.off()


</pre></code>


## Utility functions:

* theme_bottom_border: ggplot2 theme

