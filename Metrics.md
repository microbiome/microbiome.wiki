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
```

```r

print(head(cc))
```

```
##      X1                               X2 pearson qvalue
## 15  age                        Atopobium -0.6779 0.1329
## 3   age                        Aeromonas -0.5455 0.4422
## 44  age Clostridium stercorarium et rel. -0.5330 0.4422
## 123 age            Uncultured Mollicutes -0.5223 0.4422
## 93  age        Peptococcus niger et rel. -0.5170 0.4422
## 54  age        Eggerthella lenta et rel. -0.5072 0.4422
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

