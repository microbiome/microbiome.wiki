### Stability analysis

Calculate stability (average Pearson correlation) 
between the samples for phylotypes vs. samples matrix:

<pre><code>
library(microbiome)
data("toydata-hitchip")
stability <- calculate.stability(species.matrix)$stability
</pre></code>