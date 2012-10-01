### Distance matrices

Calculate dissimilarity matrix between input matrix columns. 
Examples with simulated data. See [read.profiling](reading) to use your own data files:

<pre><code>library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", data.dir = data.directory, log10 = TRUE)  
d <- distance.matrix(genus.matrix.log10.simulated, method = "pearson")
</pre></code>


### Correlation analysis

Cross-correlate input variables between two data sets (samples x features matrices; matched samples assumed; correlations calculated between features). For instance, between phylotypes and environmental variables:

Table mode:  
<pre><code>cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "table")
print(head(cc))
</pre></code>


Matrix mode plus visualization for the similarity matrix:  
<pre><code>cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "matrix")
tmp <- PlotMatrix(t(cc$cor), type = "twoway")
</pre></code>
