### Stability analysis

Calculate stability (average Pearson correlation) across samples in the given phylotypes vs. samples matrix:

<pre><code>library(microbiome)
data("toydata-hitchip")
stability <- calculate.stability(genus.matrix.log10.simulated)$stability
</pre></code>