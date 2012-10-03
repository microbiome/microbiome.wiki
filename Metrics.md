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
```

```r

print(head(cc))
```

```
##      X1                                  X2 pearson qvalue
## 91  age Papillibacter cinnamivorans et rel.  0.4729 0.5996
## 98  age           Prevotella oralis et rel.  0.4575 0.5996
## 28  age    Bryantella formatexigens et rel.  0.4501 0.5996
## 129 age                    Xanthomonadaceae  0.4266 0.5996
## 31  age      Butyrivibrio crossotus et rel.  0.3961 0.5996
## 25  age                     Bifidobacterium  0.3709 0.5996
```



Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "matrix")
```

```
## Warning: Considering only numeric annotations for
## pearson/spearman/bicor/mi
```

```r

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

![plot of chunk example3](figure/example3.png) 

