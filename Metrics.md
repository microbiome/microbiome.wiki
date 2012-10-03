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
## The following object(s) are masked from 'x (position 5)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 6)':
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
```

```r

print(head(cc))
```

```
##      X1                               X2 pearson qvalue
## 44  age Clostridium stercorarium et rel.  0.6547 0.1458
## 116 age Subdoligranulum variable at rel.  0.5222 0.5663
## 109 age       Ruminococcus obeum et rel.  0.4548 0.5663
## 117 age   Sutterella wadsworthia et rel. -0.4395 0.5663
## 7   age               Anaerobiospirillum -0.4272 0.5663
## 69  age                      Haemophilus -0.4159 0.5663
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
## The following object(s) are masked from 'x (position 6)':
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
```

```r

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

```
## Error: argument is not a matrix
```

