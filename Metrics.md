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
##      X1                                 X2 pearson qvalue
## 93  age          Peptococcus niger et rel.  0.5581 0.9889
## 63  age        Eubacterium siraeum et rel.  0.5259 0.9889
## 111 age     Sporobacter termitidis et rel.  0.4640 0.9889
## 120 age           Uncultured Chroococcales  0.4424 0.9889
## 122 age        Uncultured Clostridiales II  0.4379 0.9889
## 88  age Oscillospira guillermondii et rel.  0.4269 0.9889
```



Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "matrix")

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

![plot of chunk metrics-example3](figure/metrics-example3.png) 

