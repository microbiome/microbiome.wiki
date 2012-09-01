## Hierarchical clustering

Calculate, visualize, and save hierarchical clustering images:

<pre><code>library(microbiome)
data("toydata-hitchip") # get oligo.matrix from toy data

\# Reading oligo data matrix from file (absolute scale)
\# oligo.matrix <- read.profiling(level = "oligo", data.dir = "datadirectory/", log10 = FALSE)

png("hclust.abs.png")
hc <- calculate.hclust(oligo.matrix, method = "complete", metric = "correlation")
plot(hc, hang=-1, main = "Hierarchical clustering (absolute scale)")
dev.off()

png("hclust.log10.png")
hc <- calculate.hclust(log10(oligo.matrix), method = "complete", metric = "correlation")
plot(hc, hang=-1, main = "Hierarchical clustering (log scale)")
dev.off()
</pre></code>
