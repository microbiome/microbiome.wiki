### Phylogeny

Enrichment of higher phylogenetic levels among given phylotype list.
Examples with simulated data. See [read.profiling](reading) to use 
your own data files:


```r
# Load the package
library(microbiome)

# Load phylogeny.info from output directory
data.directory <- system.file("extdata", package = "microbiome")
phylogeny.info <- read.profiling(level = "phylogeny.full", data.dir = data.directory)

# Alternative way to read phylogeny.info
phylogeny.info <- GetPhylogeny("HITChip")

# Find species that correspond to L2 Atopobium group Change the options to
# have mapping between different taxonomic levels
levelmap("Atopobium", level.from = "L2", level.to = "species", phylogeny.info = phylogeny.info)
```

```
## $Atopobium
## [1] "Atopobium minutum"  "Atopobium parvulum"
```

```r

# Generate random list of 10 species (random list -> most likely no
# enrichments)
mylist <- sample(phylogeny.info$species, 10)

# Calculate enrichments among the L1 groups for the species list Keep only
# enrichments that are significant at 0.05 fdr-adjusted level
enr <- Phylogeneticenrichments(mylist, phylogeny.info, origlevel = "species", 
    maplevel = "L1", onlyEnriched = T, p.th = 0.05)

# No significant findings in the simulated data set
print(enr$pval.adj)
```

```
##                             pvals estimates
## Clostridium cluster XIVa 0.008899      6.71
```




### Miscellaneous

Map phylotypes between hierarchy levels:


```r
m <- levelmap(phylotypes = NULL, level.from = "species", level.to = "L2", phylogeny.info)
```


