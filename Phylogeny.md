### Phylogeny

Enrichment of higher phylogenetic levels among given phylotype list.
Examples with simulated data. See [read.profiling](reading) to use 
your own data files:


```r
# Load the package
library(microbiome)
```

```
##      Package    LibPath                                        Item      
## [1,] "affydata" "/home/lei/R/x86_64-pc-linux-gnu-library/2.15" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
```

```
## ==========================================================================
## *
## *  Package WGCNA 1.26 loaded.
## *
## *    Important note: It appears that your system supports multi-threading,
## *    but it is not enabled within WGCNA in R. 
## *    To allow multi-threading within WGCNA with all available cores, use 
## *
## *          allowWGCNAThreads()
## *
## *    within R. Use disableWGCNAThreads() to disable threading if necessary.
## *    Alternatively, set the following environment variable on your system:
## *
## *          ALLOW_WGCNA_THREADS=<number_of_processors>
## *
## *    for example 
## *
## *          ALLOW_WGCNA_THREADS=12
## *
## *    To set the environment variable in linux bash shell, type 
## *
## *           export ALLOW_WGCNA_THREADS=12
## *
## *     before running R. Other operating systems or shells will
## *     have a similar command to achieve the same aim.
## *
## ==========================================================================
```

```r

# Load phylogeny.info, from the output directory
data.directory <- system.file("extdata", package = "microbiome")
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)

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
##                 pvals estimates
## Cyanobacteria 0.01927       Inf
```




### Miscellaneous

Map phylotypes between hierarchy levels:


```r
m <- levelmap(phylotypes = NULL, level.from = "species", level.to = "L2", phylogeny.info)
```


