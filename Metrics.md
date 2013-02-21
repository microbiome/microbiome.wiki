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
# Determine sample size
N <- ncol(genus.matrix.log10.simulated)

# Create some random sample information for the metadata
metadata.simulated <- data.frame(list(sampleID = colnames(genus.matrix.log10.simulated), 
    subjectID = paste("subjectID", rep(1:4, 5)), group = sample(paste("group", 
        rep(1:4, 5))), time = paste("group", rep(1:4, 5)), age = runif(N, 0, 
        100), gender = sample(c("M", "F"), N, replace = TRUE), diet = sample(c("Apricots", 
        "Beverages", "Carrots"), N, replace = TRUE)))

# Calculate correlations between metadata and profiling data
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "table")
```

```
## The following object(s) are masked from 'x (position 3)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 23)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 24)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 25)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 26)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 27)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 28)':
## 
##     correlation, qvalue, X1, X2
```

```r

print(head(cc))
```

```
##      X1                             X2 pearson qvalue
## 109 age     Ruminococcus obeum et rel.  0.4925 0.7954
## 54  age      Eggerthella lenta et rel.  0.4764 0.7954
## 71  age Klebisiella pneumoniae et rel. -0.4577 0.7954
## 31  age Butyrivibrio crossotus et rel.  0.4158 0.7954
## 72  age   Lachnobacillus bovis et rel.  0.3934 0.7954
## 57  age       Escherichia coli et rel. -0.3872 0.7954
```



Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "matrix")

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

![plot of chunk metrics-example3](figure/metrics-example3.png) 

