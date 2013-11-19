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
##                                ID    logFC AveExpr      t  P.Value
## 42    Clostridium ramosum et rel. -0.49332   2.737 -3.170 0.004884
## 4                     Akkermansia -0.34107   3.339 -2.414 0.025645
## 9     Anaerostipes caccae et rel. -0.50018   3.853 -2.277 0.034109
## 53  Dorea formicigenerans et rel. -0.34086   4.003 -2.093 0.049520
## 113   Streptococcus bovis et rel. -0.48821   3.775 -1.959 0.064411
## 7              Anaerobiospirillum  0.08046   1.657  1.772 0.091933
## 39     Clostridium leptum et rel. -0.31244   3.784 -1.620 0.121164
## 115   Streptococcus mitis et rel. -0.32690   3.358 -1.552 0.136709
## 79                    Leminorella  0.09452   1.710  1.533 0.141105
## 72   Lachnobacillus bovis et rel.  0.30500   3.321  1.524 0.143495
##     adj.P.Val      B
## 42     0.6349 -2.665
## 4      0.8575 -3.508
## 9      0.8575 -3.654
## 53     0.8575 -3.845
## 113    0.8575 -3.979
## 7      0.8575 -4.159
## 39     0.8575 -4.296
## 115    0.8575 -4.355
## 79     0.8575 -4.370
## 72     0.8575 -4.378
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


