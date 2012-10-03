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
```

```r

print(head(cc))
```

```
##      X1                                   X2 pearson  qvalue
## 31  age       Butyrivibrio crossotus et rel.  0.6554 0.02908
## 106 age        Ruminococcus callidus et rel.  0.6512 0.02908
## 88  age   Oscillospira guillermondii et rel.  0.6066 0.04737
## 93  age            Peptococcus niger et rel.  0.5803 0.05686
## 63  age          Eubacterium siraeum et rel.  0.5337 0.06719
## 89  age Outgrouping clostridium cluster XIVa  0.5146 0.06719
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

