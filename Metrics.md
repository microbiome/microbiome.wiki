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
## The following object(s) are masked from 'x (position 13)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 14)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 15)':
## 
##     correlation, qvalue, X1, X2
```

```r

print(head(cc))
```

```
##      X1                                    X2 pearson qvalue
## 96  age Phascolarctobacterium faecium et rel.  0.4700 0.8718
## 124 age           Uncultured Selenomonadaceae  0.4279 0.8718
## 92  age    Parabacteroides distasonis et rel.  0.4241 0.8718
## 62  age           Eubacterium rectale et rel.  0.3883 0.8718
## 45  age         Clostridium symbiosum et rel.  0.3842 0.8718
## 35  age         Clostridium cellulosi et rel. -0.3517 0.8718
```



Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated))
```

```
## The following object(s) are masked from 'x (position 3)':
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
```

```r

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

```
## Error: argument is not a matrix
```

