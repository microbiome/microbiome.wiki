### Distance matrices

Calculate dissimilarity matrix between input matrix columns. 
Examples with simulated data. See [read.profiling](reading) to use your own data files:


```r
library(microbiome, quietly = TRUE)

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Warning: cannot open file
## '/home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/L2-frpa.tab':
## No such file or directory
```

```
## Error: cannot open the connection
```

```r

d <- distance.matrix(genus.matrix.log10.simulated, method = "pearson")
```

```
## Error: object 'genus.matrix.log10.simulated' not found
```



### Correlation analysis

Cross-correlate input variables between two data sets (samples x features matrices; matched samples assumed; correlations calculated between features). For instance, between phylotypes and environmental variables:


```r
# Determine sample size
N <- ncol(genus.matrix.log10.simulated)
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'ncol': Error: object 'genus.matrix.log10.simulated' not found
```

```r

# Create some random sample information for the metadata
metadata.simulated <- data.frame(list(sampleID = colnames(genus.matrix.log10.simulated), 
    subjectID = paste("subjectID", rep(1:4, 5)), group = sample(paste("group", 
        rep(1:4, 5))), time = paste("group", rep(1:4, 5)), age = runif(N, 0, 
        100), gender = sample(c("M", "F"), N, replace = TRUE), diet = sample(c("Apricots", 
        "Beverages", "Carrots"), N, replace = TRUE)))
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'colnames': Error: object 'genus.matrix.log10.simulated' not
## found
```

```r

# Calculate correlations between metadata and profiling data
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "table")
```

```
## Error: object 'metadata.simulated' not found
```

```r

print(head(cc))
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'print': Error in head(cc) : error in evaluating the argument 'x'
## in selecting a method for function 'head': Error: object 'cc' not found
```



Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "matrix")
```

```
## Error: object 'metadata.simulated' not found
```

```r

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 't': Error: object 'cc' not found
```

