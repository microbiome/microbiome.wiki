### Stability analysis

Calculate stability (average Pearson correlation) across samples in the given phylotypes vs. samples matrix:

<pre><code>library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", data.dir = data.directory, log10 = TRUE)  
stability <- calculate.stability(genus.matrix.log10.simulated)$stability
</pre></code>