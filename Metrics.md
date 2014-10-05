### Distance matrices

Calculate dissimilarity matrix between input matrix columns. Here with simulated example data. See [read.profiling](reading) to use your own data files.


```r
library(microbiome, quietly = TRUE)

# Microbiota profiling data. Read as: bacteria x samples matrix
data(peerj32)  # From https://peerj.com/articles/32/
l2.log10.simulated <- t(peerj32$microbes)

d <- distance.matrix(l2.log10.simulated, method = "spearman")
```


### Correlation analysis

Cross-correlate input variables between two data sets (samples x features matrices; matched samples assumed; correlations calculated between features). For instance, between phylotypes and environmental variables:


```r
# Determine sample size
N <- ncol(l2.log10.simulated)

# Create some random sample information for the metadata
metadata.simulated <- data.frame(list(
              sampleID = colnames(l2.log10.simulated),
	      subjectID = paste("subjectID", rep(1:4, 5)),
	      group = sample(paste("group", rep(1:4, 5))),
	      time = paste("group", rep(1:4, 5)),
              age = runif(N, 0, 100),
              gender = sample(c("M", "F"), N, replace = TRUE),
              diet = sample(c("Apricots", "Beverages", "Carrots"), 
	      N, replace = TRUE)))
```

```
## Error: arguments imply differing number of rows: 44, 20
```

```r
# Calculate correlations between metadata and profiling data
cc <- cross.correlate(metadata.simulated, t(l2.log10.simulated), 
      			mode = "table", p.adj.method = "BY")
```

```
<<<<<<< HEAD
## Error: 'x' and 'y' must have the same length
=======
## Error: object 'metadata.simulated' not found
>>>>>>> 19a59384b85504870f957ca3ff3e9be41803e8fc
```

```r
print(head(cc))
```

```
<<<<<<< HEAD
## Error: error in evaluating the argument 'x' in selecting a method for function 'head': Error: object 'cc' not found
=======
## Error: object 'cc' not found
>>>>>>> 19a59384b85504870f957ca3ff3e9be41803e8fc
```



Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(l2.log10.simulated), mode = "matrix")
```

```
<<<<<<< HEAD
## Error: 'x' and 'y' must have the same length
=======
## Error: object 'metadata.simulated' not found
>>>>>>> 19a59384b85504870f957ca3ff3e9be41803e8fc
```

```r
tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

```
## Error: object 'cc' not found
```
