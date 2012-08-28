### Phylogeny

Enrichment of higher phylogenetic levels among given phylotype list:

<pre><code>
library(microbiome)
data("toydata-hitchip")
#oligomap <- read.profiling("datadirectory/", "oligomap")
mylist <- sample(oligomap$species, 10) # random list -> most likely no enrichments
enr <- Phylogeneticenrichments(mylist, oligomap, origlevel = "species", maplevel = "L1", onlyEnriched = T, p.th = 0.05)
print(enr$pvalues)
</pre></code>


### Miscellaneous

Map phylotypes between hierarchy levels:

<pre><code>
#oligomap <- read.profiling("datadirectory/", "oligomap")
m <- levelmap(phylotypes = NULL, level.from = "species", level.to = "L2", oligomap)
</pre></code>
