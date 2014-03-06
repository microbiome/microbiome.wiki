

## Group-wise comparisons

Let us first read simulated example data.  See
[read.profiling](reading) on how to use your own data.


```r
# Load the package
library(microbiome)

# Load data (here simulated example data)
data.directory <- system.file("extdata", package = "microbiome")
dat <- read.profiling(level = "L2", method = "frpa", data.dir = data.directory, 
    log10 = TRUE)

# Read simulated example metadata
library(gdata)
metadata.file <- paste(data.directory, "/metadata.xls", sep = "")
metadata <- read.xls(metadata.file, as.is = TRUE)

# Ensure that the samples are in the same order in HITChip data and metadata
metadata <- metadata[colnames(dat), ]
head(metadata)
```

```
##      sampleID time age bmi subjectID group gender diet  X
## NA       <NA>   NA  NA  NA      <NA>  <NA>   <NA> <NA> NA
## NA.1     <NA>   NA  NA  NA      <NA>  <NA>   <NA> <NA> NA
## NA.2     <NA>   NA  NA  NA      <NA>  <NA>   <NA> <NA> NA
## NA.3     <NA>   NA  NA  NA      <NA>  <NA>   <NA> <NA> NA
## NA.4     <NA>   NA  NA  NA      <NA>  <NA>   <NA> <NA> NA
## NA.5     <NA>   NA  NA  NA      <NA>  <NA>   <NA> <NA> NA
```


### Two-group comparison (Wilcoxon test)

Compare males and females in simulated toy data. The sampleIDs in G1
and G2 must match with input matrix columns. Compare two sample groups
and return adjusted p-values for each phylotype. This test uses
unpaired Wilcoxon test with BH correction.


```r
# Define your sample groups
males <- subset(metadata, gender == "M")$sampleID
females <- subset(metadata, gender == "F")$sampleID

# Calculate Wilcoxon test with BH p-value correction for genus.matrix
pval <- check.wilcoxon(dat, G1 = males, G2 = females, p.adjust.method = "BH", 
    sort = TRUE)

# Investigate the top findings
head(pval)
```



### Comparison of multiple groups (ANOVA)

If you have more than two groups, use ANOVA. NOTE: the HITChip data
(dat) must be at log10 scale!


```r
# Define sample groups based on a selected metadata column
group <- metadata$diet
names(group) <- metadata$sampleID

# Calculate p-values for multi-group comparison
pvals <- check.anova(dat, group, p.adjust.method = "BH", sort = FALSE)

# Write the results to a table
write.table(pvals, file = "myfile.tab", quote = F)
```



## Limma

Limma is the another method for pairwise comparisons. See the separate
[limma page](limma).
