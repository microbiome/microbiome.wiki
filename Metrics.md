### Distance matrices

Calculate dissimilarity matrix between input matrix columns. 
Examples with simulated data. See [read.profiling](reading) to use your own data files:


```r
library(microbiome)

data.directory <- system.file("extdata/", package = "microbiome")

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
## The following object(s) are masked from 'x (position 7)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 8)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 9)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 10)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 11)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 12)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 13)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 14)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 15)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 16)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 17)':
## 
##     correlation, qvalue, X1, X2
```

```r

print(head(cc))
```

```
##      X1                                X2 pearson qvalue
## 63  age       Eubacterium siraeum et rel.  0.4647 0.9837
## 122 age       Uncultured Clostridiales II  0.4495 0.9837
## 33  age Catenibacterium mitsuokai et rel. -0.4299 0.9837
## 30  age                      Burkholderia  0.4238 0.9837
## 129 age                  Xanthomonadaceae  0.4101 0.9837
## 66  age                      Fusobacteria -0.3658 0.9837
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
## The following object(s) are masked from 'x (position 8)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 9)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 10)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 11)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 12)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 13)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 14)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 15)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 16)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 17)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 18)':
## 
##     correlation, qvalue, X1, X2
```

```r

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

```
## Error: argument is not a matrix
```

