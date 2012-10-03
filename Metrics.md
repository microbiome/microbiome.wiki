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

```r

print(head(cc))
```

```
##     X1                                 X2 pearson qvalue
## 39 age         Clostridium leptum et rel. -0.4756 0.9781
## 48 age Coprobacillus catenaformis et rel.  0.4603 0.9781
## 34 age                         Clostridia -0.4072 0.9781
## 1  age                   Actinomycetaceae -0.3465 0.9781
## 42 age        Clostridium ramosum et rel. -0.3387 0.9781
## 79 age                        Leminorella  0.3053 0.9781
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

