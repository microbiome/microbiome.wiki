### Calculate diversity indices

Alternative ways to estimate diversity, richness, and evenness for the samples (NOTE: oligo.matrix must be in absolute scale, not log10!). Examples with simulated data. See [read.profiling](reading) to use your own data files:


```r
library(microbiome, quietly = TRUE)
```

```
## Loading required package: permute
## Loading required package: lattice
## This is vegan 2.0-10
## 
## microbiome R package (microbiome.github.com)
## Copyright (C) 2011-2014 Leo Lahti and Jarkko Salojarvi <microbiome-admin@googlegroups.com>
## This program comes with ABSOLUTELY NO WARRANTY.
## This is free software, and you are welcome to redistribute it under the FreeBSD open source license.
## 
## 
## Attaching package: 'microbiome'
## 
## The following object is masked from 'package:vegan':
## 
##     diversity
## 
## The following object is masked from 'package:lattice':
## 
##     densityplot
```

```r
data.directory <- system.file("extdata", package = "microbiome")
oligo.matrix.nolog <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)
```

```
## Reading /home/antagomir/R/x86_64-pc-linux-gnu-library/3.0/microbiome/extdata/oligoprofile.tab
```

```r

# NOTE: use absolute-scale data for diversity calculations (no logarithm!)
my.data <- oligo.matrix.nolog

# This will return a samples x indices table with richness, evenness and
# diversity collected in one table
div.table <- estimate.diversity(my.data, diversity.index = "shannon")

# Estimate richness, evenness, and diversity separately
di <- diversity(my.data, diversity.index = "shannon")
ri <- richness(my.data, det.th = NULL)
ev <- evenness(my.data, det.th = NULL)
```



### Diversity boxplot

Produce diversity boxplot for your selected sample groups. NOTE: colors and sample groups are specified before function call. To tune y-axis limits, use 'ylim' argument. For other options, see help(diversity.boxplot).


```r
# Define sample groups Alternatively, read metadata from file. See
# https://github.com/microbiome/microbiome/wiki/reading for details
# sample.groups <- metadata$group
sample.groups <- list()
sample.groups$Group1 <- colnames(my.data)[1:3]
sample.groups$Group2 <- colnames(my.data)[4:6]

# Plot diversity boxplots
res <- diversity.boxplot(my.data, sample.groups, diversity.index = "shannon")
```

![plot of chunk diversity-example2](figure/diversity-example2.png) 

```r

# The function also returns the sample groups and diversity values used for
# the plot
sample.groups <- res$sample.groups
div.table <- res$diversity.table
```


Writing diversity table into file:


```r
output.dir <- "./"
write.table(div.table, file = paste(output.dir, "/DiversityTable.tab", sep = ""), 
    sep = "\t")
```



### Phylotype-specific diversity tables

Retrieve phylotypes x samples table which presents diversity within each higher-level taxonomic category for each sample.


```r
library(microbiome)

# Read oligo-level data
data.directory <- system.file("extdata", package = "microbiome")
oligo.matrix.nolog <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)
```

```
## Reading /home/antagomir/R/x86_64-pc-linux-gnu-library/3.0/microbiome/extdata/oligoprofile.tab
```

```r

# Read mappings between taxonomic levels
phylogeny.info <- GetPhylogeny("HITChip", "filtered")
```

```
## Reading /home/antagomir/R/x86_64-pc-linux-gnu-library/3.0/microbiome/extdata/phylogeny.filtered.tab
```

```r

# Produce phylotypes vs. samples diversity table
divtab <- diversity.table(oligo.matrix.nolog, phylogeny.info, level.from = "L1", 
    level.to = "oligo", diversity.index = "shannon")
```

```
## Error: Provide input data matrix that corresponds to the target level ie.
## level.to argument!
```


### Estimating relative abundancies


```r
# NOTE: estimate relative abundancies for phylotypes based on absolute-scale
# data for diversity calculations (no logarithm!)
rel <- relative.abundance(my.data, det.th = NULL)
```

```
## Warning: Applying detection threshold at 0.8 quantile: 232.026771597465
```



### Abundance table

Calculate abundancies: discretize matrix to form abundancy table of form j, nj where j is number of counts and nj is number of phylotypes with the corresponding counts. This format is often required by richness estimation:


```r
abu <- make.abundancy.table(log10(oligo.matrix.nolog), det.th = 0, discretization.resolution = 1)
```

