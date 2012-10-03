### Distance matrices

Calculate dissimilarity matrix between input matrix columns. 
Examples with simulated data. See [read.profiling](reading) to use your own data files:


```r
library(microbiome)

data.directory <- system.file("extdata/", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Logarithmizing the data
```

```r

d <- distance.matrix(genus.matrix.log10.simulated, method = "pearson")
```



### Correlation analysis

Cross-correlate input variables between two data sets (samples x features matrices; matched samples assumed; correlations calculated between features). For instance, between phylotypes and environmental variables:


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "table")
```

```
## Warning: Considering only numeric annotations for
## pearson/spearman/bicor/mi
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
```

```r

print(head(cc))
```

```
##      X1                               X2 pearson qvalue
## 19  age       Bacteroides ovatus et rel.  0.5221 0.5019
## 24  age     Bacteroides vulgatus et rel.  0.5182 0.5019
## 41  age Clostridium orbiscindens et rel.  0.4858 0.5019
## 23  age    Bacteroides uniformis et rel.  0.4753 0.5019
## 20  age     Bacteroides plebeius et rel.  0.4615 0.5019
## 118 age               Tannerella et rel.  0.4594 0.5019
```



Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated))
```

```
## Warning: Considering only numeric annotations for
## pearson/spearman/bicor/mi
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
```

```r

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

```
## Error: argument is not a matrix
```

