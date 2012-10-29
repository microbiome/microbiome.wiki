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

print(head(cc))
```

```
##      X1                               X2 pearson qvalue
## 110 age                         Serratia  0.4739 0.8774
## 108 age    Ruminococcus lactaris et rel. -0.4475 0.8774
## 105 age      Ruminococcus bromii et rel. -0.4263 0.8774
## 41  age Clostridium orbiscindens et rel. -0.4243 0.8774
## 59  age Eubacterium cylindroides et rel. -0.4084 0.8774
## 112 age                   Staphylococcus  0.4083 0.8774
```



Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated))
```

```
## The following object(s) are masked from 'x (position 3)':
## 
##     correlation, qvalue, X1, X2
```

```r

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

```
## Error: argument is not a matrix
```

