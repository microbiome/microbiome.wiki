### Phylogeny

Enrichment of higher phylogenetic levels among given phylotype list.
Examples with simulated data. See [read.profiling](reading) to use your own data files:

<pre><code>\# Load the package 
library(microbiome)  
\# Load phylogeny.info
data("phylogeny")  
\# Find species that correspond to L2 Atopobium group
\# Change the options to have mapping between different taxonomic levels
levelmap("Atopobium", level.from = "L2", level.to = "species", phylogeny.info = phylogeny.info)  
\# Generate random list of 10 species
\# (random list -> most likely no enrichments)
mylist <- sample(phylogeny.info$species, 10)   
\# Calculate enrichments among the L1 groups for the species list
\# Keep only enrichments that are significant at 0.05 fdr-adjusted level
enr <- Phylogeneticenrichments(mylist, phylogeny.info, origlevel = "species", maplevel = "L1", onlyEnriched = T, p.th = 0.05)  
\# No significant findings in the simulated data set
print(enr$pval.adj) 
</pre></code>


### Miscellaneous

Map phylotypes between hierarchy levels:

<pre><code>m <- levelmap(phylotypes = NULL, level.from = "species", level.to = "L2", phylogeny.info)
</pre></code>
