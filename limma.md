### Limma analysis

A basic example of limma analysis with simulated random data. For more details, see [limma homepage](http://bioinf.wehi.edu.au/limma/) and [limma User's guide](http://www.lcg.unam.mx/~lcollado/R/resources/limma-usersguide.pdf)


```r

# Get example data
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
hitchip.matrix <- l2.log.simulated

# Define two random groups for demonstration purpose
g1 <- sample(colnames(hitchip.matrix), 10)
g2 <- setdiff(colnames(hitchip.matrix), g1)

# Compare the two groups with limma
library(limma)

# Prepare the design matrix which states the groups for each sample in the
# hitchip.matrix
design <- cbind(intercept = 1, Grp2vs1 = c(rep(0, length(g1)), rep(1, length(g2))))
rownames(design) <- c(g1, g2)
design <- design[colnames(hitchip.matrix), ]

# NOTE: results and p-values are given for all groupings in the design
# matrix Now focus on the second grouping ie. pairwise comparison
coef.index <- 2

# Fit the limma model
fit <- lmFit(hitchip.matrix, design)
fit <- eBayes(fit)

# Summarise or plot the results
topTable(fit, coef = coef.index)
```

```
##                                     ID    logFC AveExpr      t P.Value
## 41    Clostridium orbiscindens et rel.  0.31568   4.161  2.131 0.04588
## 105        Ruminococcus bromii et rel.  0.52652   3.439  1.860 0.07796
## 31      Butyrivibrio crossotus et rel.  0.29777   3.793  1.733 0.09872
## 128                   Wissella et rel. -0.11619   1.758 -1.718 0.10155
## 81        Megasphaera elsdenii et rel.  0.32029   2.620  1.657 0.11338
## 112                     Staphylococcus -0.16803   2.034 -1.605 0.12439
## 4                          Akkermansia  0.23527   3.339  1.549 0.13728
## 88  Oscillospira guillermondii et rel.  0.43621   4.006  1.490 0.15198
## 3                            Aeromonas -0.06240   1.694 -1.431 0.16802
## 16                            Bacillus -0.06424   2.176 -1.369 0.18655
##     adj.P.Val      B
## 41     0.9943 -3.810
## 105    0.9943 -4.077
## 31     0.9943 -4.195
## 128    0.9943 -4.209
## 81     0.9943 -4.263
## 112    0.9943 -4.309
## 4      0.9943 -4.357
## 88     0.9943 -4.406
## 3      0.9943 -4.453
## 16     0.9943 -4.503
```

```r

# Q-Q plot
qqt(fit$t[, coef.index], df = fit$df.residual + fit$df.prior)
abline(0, 1)
```

![plot of chunk limma-example](figure/limma-example1.png) 

```r

# Volcano plot
volcanoplot(fit, coef = coef.index, highlight = coef.index)
```

![plot of chunk limma-example](figure/limma-example2.png) 

```r

# Adjusted p-values; show all significant ones
pvalues <- p.adjust(fit$p.value[, coef.index], method = "fdr")
names(pvalues) <- unname(unlist(fit$genes))
print(sort(pvalues[pvalues < 0.05]))
```

```
## named numeric(0)
```


