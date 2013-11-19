### Limma analysis

A basic example of limma analysis with simulated random data. For more details, see [limma homepage](http://bioinf.wehi.edu.au/limma/)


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
##                                    ID  logFC AveExpr     t P.Value
## 55     Enterobacter aerogenes et rel. 0.1953   2.788 2.598 0.01733
## 28   Bryantella formatexigens et rel. 0.3120   3.518 1.985 0.06124
## 113       Streptococcus bovis et rel. 0.4631   3.775 1.841 0.08075
## 108     Ruminococcus lactaris et rel. 0.4234   2.942 1.722 0.10081
## 128                  Wissella et rel. 0.1162   1.758 1.718 0.10148
## 36        Clostridium colinum et rel. 0.2633   2.887 1.653 0.11420
## 115       Streptococcus mitis et rel. 0.3450   3.358 1.649 0.11493
## 114 Streptococcus intermedius et rel. 0.1652   2.649 1.593 0.12715
## 68                     Granulicatella 0.1358   1.796 1.516 0.14535
## 33  Catenibacterium mitsuokai et rel. 0.1705   2.088 1.514 0.14604
##     adj.P.Val      B
## 55     0.9618 -3.316
## 28     0.9618 -3.957
## 113    0.9618 -4.095
## 108    0.9618 -4.206
## 128    0.9618 -4.209
## 36     0.9618 -4.267
## 115    0.9618 -4.270
## 114    0.9618 -4.319
## 68     0.9618 -4.384
## 33     0.9618 -4.386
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


