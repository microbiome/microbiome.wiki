### Distance matrices

Calculate dissimilarity matrix between input matrix columns. 
Examples with simulated data. See [read.profiling](reading) to use your own data files:


```r
library(microbiome, quietly = TRUE)

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)

d <- distance.matrix(genus.matrix.log10.simulated, method = "spearman")
```



### Correlation analysis

Cross-correlate input variables between two data sets (samples x features matrices; matched samples assumed; correlations calculated between features). For instance, between phylotypes and environmental variables:


```r
# Determine sample size
N <- ncol(genus.matrix.log10.simulated)

# Create some random sample information for the metadata
metadata.simulated <- data.frame(list(sampleID = colnames(genus.matrix.log10.simulated), 
    subjectID = paste("subjectID", rep(1:4, 5)), group = sample(paste("group", 
        rep(1:4, 5))), time = paste("group", rep(1:4, 5)), age = runif(N, 0, 
        100), gender = sample(c("M", "F"), N, replace = TRUE), diet = sample(c("Apricots", 
        "Beverages", "Carrots"), N, replace = TRUE)))

# Calculate correlations between metadata and profiling data
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "table")

print(head(cc))
```

```
##      X1                              X2 Correlation  p.adj
## 63  age     Eubacterium siraeum et rel.     -0.3915 0.9963
## 76  age Lactobacillus plantarum et rel.     -0.3704 0.9963
## 120 age        Uncultured Chroococcales     -0.3606 0.9963
## 129 age                Xanthomonadaceae     -0.3466 0.9963
## 124 age     Uncultured Selenomonadaceae     -0.3241 0.9963
## 75  age   Lactobacillus gasseri et rel.     -0.3241 0.9963
```

cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "table", verbose = T)


Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "matrix")

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

![plot of chunk metrics-example3](figure/metrics-example3.png) 

