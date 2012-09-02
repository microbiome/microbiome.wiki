## Hierarchical clustering

Calculate, visualize, and save hierarchical clustering image. Examples with simulated data; see [read.profiling](reading) for how to read oligo-level data from your selected data directory.

<pre><code>\# Load the package
library(microbiome)  
\# Load simulated data (including oligo.matrix.nolog.simulated at absolute scale)
data("toydata-hitchip")  
\# Hierarchical clustering plot with absolute scale (write into png file)
png("hclust.abs.png")
hc <- calculate.hclust(oligo.matrix.nolog.simulated, method = "complete", metric = "correlation")
plot(hc, hang=-1, main = "Hierarchical clustering (absolute scale)")
dev.off()  
\# Hierarchical clustering plot with log10 scale (write into png file)
png("hclust.log10.png")
hc <- calculate.hclust(log10(oligo.matrix.nolog.simulated), method = "complete", metric = "correlation")
plot(hc, hang=-1, main = "Hierarchical clustering (log10 scale)")
dev.off()
</pre></code>
