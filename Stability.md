### Stability analysis

Give input data 'dat' as phylotypes vs. samples matrix and calculate
stability as average Pearson correlation between the samples:

<pre><code>
library(microbiome)
data("toydata-hitchip")
stability <- calculate.stability(species.matrix)$stability
</pre></code>