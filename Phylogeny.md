### Phylogeny

Enrichment of higher phylogenetic levels among given phylotype list.
Examples with simulated data. See [read.profiling](reading) to use your own data files:

<pre><code>library(microbiome)
data("toydata-hitchip")
mylist <- sample(oligomap$species, 10) # random list -> most likely no enrichments
enr <- Phylogeneticenrichments(mylist, oligomap, origlevel = "species", maplevel = "L1", onlyEnriched = T, p.th = 0.05)
print(enr$pvalues) \# No significant findings in the simulated data set
</pre></code>


### Miscellaneous

Map phylotypes between hierarchy levels:

<pre><code>m <- levelmap(phylotypes = NULL, level.from = "species", level.to = "L2", oligomap)
</pre></code>
