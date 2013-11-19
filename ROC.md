### ROC analysis

A basic example of ROC/AUC analysis with simulated random data.


```r
library(microbiome, quietly = TRUE)
data.directory <- system.file("extdata", package = "microbiome")
l2.log.simulated <- read.profiling(level = "L2", data.dir = data.directory, 
    log10 = TRUE)
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/L2-frpa.tab
```

```
## Logarithmizing the data
```

```r

# Get some data
hitchip.matrix <- l2.log.simulated

# Define two random groups for demonstration purpose
g1 <- sample(colnames(hitchip.matrix), 10)
g2 <- setdiff(colnames(hitchip.matrix), g1)

# Compare the two groups with t-test
pvalues <- c()
for (tax in rownames(hitchip.matrix)) {
    pvalues[[tax]] <- t.test(hitchip.matrix[tax, g1], hitchip.matrix[tax, g2])$p.value
}

# Order the taxa based on the p-values
ordered.results <- names(sort(pvalues))

# Assume there are some known true positives (here just randomly picked
# for demonstration)
true.positives <- sample(rownames(hitchip.matrix), 10)

# Overall ROC analysis
res <- roc(ordered.results, true.positives)
print(res)
```

```
## $tpr
##   [1] 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0
##  [18] 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1
##  [35] 0.1 0.1 0.1 0.2 0.2 0.2 0.2 0.2 0.2 0.3 0.3 0.3 0.3 0.3 0.3 0.3 0.3
##  [52] 0.3 0.3 0.4 0.4 0.5 0.5 0.5 0.5 0.5 0.5 0.5 0.5 0.5 0.5 0.5 0.5 0.5
##  [69] 0.6 0.6 0.6 0.6 0.6 0.6 0.6 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.7
##  [86] 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.7 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8
## [103] 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8 0.8
## [120] 0.8 0.8 0.8 0.8 0.8 0.9 1.0 1.0 1.0 1.0 1.0
## 
## $fpr
##   [1] 0.008333 0.016667 0.025000 0.033333 0.041667 0.050000 0.058333
##   [8] 0.066667 0.075000 0.083333 0.091667 0.100000 0.108333 0.116667
##  [15] 0.125000 0.133333 0.141667 0.141667 0.150000 0.158333 0.166667
##  [22] 0.175000 0.183333 0.191667 0.200000 0.208333 0.216667 0.225000
##  [29] 0.233333 0.241667 0.250000 0.258333 0.266667 0.275000 0.283333
##  [36] 0.291667 0.300000 0.300000 0.308333 0.316667 0.325000 0.333333
##  [43] 0.341667 0.341667 0.350000 0.358333 0.366667 0.375000 0.383333
##  [50] 0.391667 0.400000 0.408333 0.416667 0.416667 0.425000 0.425000
##  [57] 0.433333 0.441667 0.450000 0.458333 0.466667 0.475000 0.483333
##  [64] 0.491667 0.500000 0.508333 0.516667 0.525000 0.525000 0.533333
##  [71] 0.541667 0.550000 0.558333 0.566667 0.575000 0.575000 0.583333
##  [78] 0.591667 0.600000 0.608333 0.616667 0.625000 0.633333 0.641667
##  [85] 0.650000 0.658333 0.666667 0.675000 0.683333 0.691667 0.700000
##  [92] 0.708333 0.716667 0.716667 0.725000 0.733333 0.741667 0.750000
##  [99] 0.758333 0.766667 0.775000 0.783333 0.791667 0.800000 0.808333
## [106] 0.816667 0.825000 0.833333 0.841667 0.850000 0.858333 0.866667
## [113] 0.875000 0.883333 0.891667 0.900000 0.908333 0.916667 0.925000
## [120] 0.933333 0.941667 0.950000 0.958333 0.966667 0.966667 0.966667
## [127] 0.975000 0.983333 0.991667 1.000000
```

```r

# Calculate ROC/AUC value
auc <- roc.auc(ordered.results, true.positives)
print(auc)
```

```
## [1] 0.4625
```

```r

# Plot ROC curve
roc.plot(ordered.results, true.positives)
```

![plot of chunk roc-example](figure/roc-example.png) 


