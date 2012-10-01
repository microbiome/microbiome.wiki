### Matrix visualization

Matrix heatmaps:

<pre><code>
library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", data.dir = data.directory, log10 = TRUE)  
tmp <- PlotMatrix(genus.matrix.log10.simulated, type = "twoway")
</pre></code>

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes):

* project.data

