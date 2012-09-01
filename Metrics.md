### Distance matrices

Calculate distance matrix between input matrix columns:

<pre><code>
library(microbiome)
data("toydata-hitchip")
d <- distance.matrix(genus.matrix, method = "pearson")
</pre></code>


### Correlation analysis

Cross-correlate input variables between two data sets 
(samples x features matrices; matched samples assumed; correlations calculated 
between features). For instance, between phylotypes and environmental variables:

<pre><code>
cc <- cross.correlate(metadata.df, t(genus.matrix), mode = "table")
print(head(cc))
</pre></code>