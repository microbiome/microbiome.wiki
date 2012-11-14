### Distance matrices

Calculate dissimilarity matrix between input matrix columns. 
Examples with simulated data. See [read.profiling](reading) to use your own data files:


```r
library(microbiome)

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)

d <- distance.matrix(genus.matrix.log10.simulated, method = "pearson")
```



### Correlation analysis

Cross-correlate input variables between two data sets (samples x features matrices; matched samples assumed; correlations calculated between features). For instance, between phylotypes and environmental variables:


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "table")
```

```
## The following object(s) are masked from 'x (position 3)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 4)':
## 
##     correlation, qvalue, X1, X2
```

```
## Error: Non-numeric argument to mathematical function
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
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated))
```

```
## The following object(s) are masked from 'x (position 3)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 4)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 5)':
## 
##     correlation, qvalue, X1, X2
```

```
## Error: Non-numeric argument to mathematical function
```

```r

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 't': Error: object 'cc' not found
```

