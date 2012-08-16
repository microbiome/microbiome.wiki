### Hierarchical clustering

Calculate and visualize hierarchical clustering:

<pre><code>
library(microbiome)
oligodata <- read.profiling("datadirectory/", "oligo")
hc <- calculate.hclust(oligodata, hclust.method = "complete", metric = "correlation")
png("hclust.log10.png")
plot(hc$log10, hang=-1, main = "Hierarchical clustering, oligolevel, log10")
dev.off()
png("hclust.abs.png")
plot(hc$raw, hang=-1, main = "Hierarchical clustering, oligolevel, raw")
dev.off()
</pre></code>