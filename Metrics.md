### Distance matrices

Calculate dissimilarity matrix between input matrix columns. 
Examples with simulated data. See [read.profiling](reading) to use your own data files:

<pre><code>library(microbiome)
data("toydata-hitchip")
d <- distance.matrix(genus.matrix.simulated, method = "pearson")
</pre></code>


### Correlation analysis

Cross-correlate input variables between two data sets (samples x features matrices; matched samples assumed; correlations calculated between features). For instance, between phylotypes and environmental variables:

<pre><code>cc <- cross.correlate(metadata.simulated, t(genus.matrix.simulated), mode = "table")
print(head(cc))
</pre></code>