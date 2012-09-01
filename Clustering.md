## Hierarchical clustering

Calculate, visualize, and save hierarchical clustering image. Examples with simulated data; see [read.profiling](reading) for how to read oligo-level data from your selected data directory.

<pre><code>library(microbiome)
data("toydata-hitchip") # get oligo.matrix from toy data  
png("hclust.abs.png")
hc <- calculate.hclust(oligo.matrix, method = "complete", metric = "correlation")
plot(hc, hang=-1, main = "Hierarchical clustering (absolute scale)")
dev.off()  
png("hclust.log10.png")
hc <- calculate.hclust(log10(oligo.matrix), method = "complete", metric = "correlation")
plot(hc, hang=-1, main = "Hierarchical clustering (log scale)")
dev.off()
</pre></code>
