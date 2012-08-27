### Phylogeny

Enrichment of higher phylogenetic levels among given phylotype list:

<pre><code>
library(microbiome)
data("toydata-hitchip")
#phylogeny <- read.profiling("datadirectory/", "phylogeny")
mylist <- sample(phylogeny$species, 10) # random list -> most likely no enrichments
enr <- Phylogeneticenrichments(mylist, phylogeny, origlevel = "species", maplevel = "level.1", onlyEnriched = T, p.th = 0.05)
print(enr$pvalues)
</pre></code>


### Miscellaneous

Map phylotypes between hierarchy levels:

<pre><code>
#phylogeny <- read.profiling("datadirectory/", "phylogeny")
m <- levelmap(phylotypes = NULL, level.from = "species", level.to = "level.2", phylogeny)
</pre></code>
