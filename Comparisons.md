
# Limma

Limma is the recommended method for pairwise comparisons. See the separate [limma page](limma).

# Wilcoxon test

Examples on comparing two sample groups based on simulated data. 
See [read.profiling](reading) to use your own data files:


### Graphical user interface 

Compare two sample groups and return adjusted p-values for each phylotype. This test uses unpaired Wilcoxon test with BH correction. For more options, see the command line version below.



```r
# Load the package
library(microbiome)

# Load simulated data
data.directory <- system.file("extdata", package = "microbiome")
dat <- read.profiling(level = "L2", method = "frpa", data.dir = data.directory, 
    log10 = TRUE)

# Read simulated metadata
library(gdata)
metadata <- read.xls("metadata.xls", as.is = TRUE)
```


### Two-group comparison

Compare males and females in simulated toy data. The sampleIDs in G1
and G2 must match with input matrix columns (in ):


```r
# Calculate Wilcoxon test with BH p-value correction for genus.matrix
males <- subset(metadata, gender == "M")$sampleID
females <- subset(metadata, gender == "F")$sampleID
pval <- check.wilcoxon(dat, G1 = males, G2 = females, p.adjust.method = "BH", 
    sort = TRUE)

# Investigate the top findings
head(pval)
```



### Comparison of multiple groups

If you have more than two groups, you need to use another test


```r
# Define sample groups based on a selected metadata column
group <- metadata$diet
names(group) <- metadata$sampleID

# Calculate p-values for multi-group comparison
pvals <- check.anova(dat, group, p.adjust.method = "BH", sort = FALSE)

# Write the results to a table
write.table(pvals, file = "myfile.tab", quote = F)

```


