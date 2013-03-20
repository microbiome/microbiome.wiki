# Wilcoxon test

Examples on comparing two sample groups based on simulated data. 
See [read.profiling](reading) to use your own data files:


### Graphical user interface 

Compare two sample groups and return adjusted p-values for each phylotype. This test uses unpaired Wilcoxon test with BH correction. For more options, see the command line version below.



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

# Load simulated data
data.directory <- system.file("extdata", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)

# Read simulated metadata
metadata.example.file <- paste(data.directory, "/metadata.tab", sep = "")
metadata.simulated <- read.csv(metadata.example.file, sep = "\t", as.is = TRUE)
```


Compare males and females in simulated toy data. The sampleIDs in G1
and G2 must match with input matrix columns (in
genus.matrix.log10.simulated):


```r
# Calculate Wilcoxon test with BH p-value correction for genus.matrix
males <- subset(metadata.simulated, gender == "M")$sampleID
females <- subset(metadata.simulated, gender == "F")$sampleID
pval <- check.wilcoxon(genus.matrix.log10.simulated, G1 = males, G2 = females, 
    p.adjust.method = "BH")
```



```r
# Same, but specify file in function arguments
data.directory <- system.file("extdata", package = "microbiome")
my.file <- paste(data.directory, "L2-frpa.tab", sep = "/")
pval <- check.wilcoxon(fnam = my.file, p.adjust.method = "BH")
```



### Command line examples

More flexibility and further options are available through command line. Modify the function arguments as needed:


```r
# Specify the groups (for paired test: check that the paired values are in
# the same order in both groups)
groups <- list()
groups[["group1"]] <- colnames(genus.matrix.log10.simulated)[1:3]
groups[["group2"]] <- colnames(genus.matrix.log10.simulated)[4:6]

# Alternatively, read metadata from file. See
# https://github.com/microbiome/microbiome/wiki/reading for details groups
# <- lapply(split(metadata.simulated, metadata.simulated$group), function
# (x) {as.character(x$sampleID)})

# Run Wilcoxon test for each phylotype between groups 1 and 2 (paired:
# TRUE/FALSE)
group1 <- groups[[1]]  # NOTE: group is list of indices or names for elements
group2 <- groups[[2]]
pval <- apply(genus.matrix.log10.simulated, 1, function(x) {
    wilcox.test(x[group1], x[group2], paired = FALSE)$p.value
})

# Split the data in two matrices and perform comparison row-wise:
mat1 <- genus.matrix.log10.simulated[, group1]
mat2 <- genus.matrix.log10.simulated[, group2]
pval <- sapply(rownames(mat1), function(nam) {
    wilcox.test(as.numeric(mat1[nam, ]), as.numeric(mat2[nam, ]), paired = FALSE)$p.value
})

# Get false discovery rates (FDR); see help(p.adjust) for further options;
# defaults to Benjamini-Hochberg fdr
pval.adj <- p.adjust(pval, method = "fdr")

# Sort phylotypes by p-values
o <- order(pval)

# Arrange ordered results into table
tab <- cbind(p.value = pval[o], FDR = pval.adj[o])
```



```r
# Investigate the results
head(tab)
```

```
##                                   p.value    FDR
## Akkermansia                           0.1 0.4643
## Alcaligenes faecalis et rel.          0.1 0.4643
## Anaerotruncus colihominis et rel.     0.1 0.4643
## Aquabacterium                         0.1 0.4643
## Bacteroides intestinalis et rel.      0.1 0.4643
## Bacteroides splachnicus et rel.       0.1 0.4643
```


