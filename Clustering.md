## Hierarchical clustering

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
