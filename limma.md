### Limma analysis

A basic example of limma analysis with simulated random data. For more details, see [limma homepage](http://bioinf.wehi.edu.au/limma/) and [limma User's guide](http://www.lcg.unam.mx/~lcollado/R/resources/limma-usersguide.pdf). For discussion on why limma is preferred over t-test, see [this article](http://www.plosone.org/article/info:doi/10.1371/journal.pone.0012336).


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
# Modify hitchip matrix so that there are a few significant differences
altered.taxa <- sample(rownames(hitchip.matrix), 10)
hitchip.matrix[altered.taxa, g1] <- hitchip.matrix[altered.taxa, g1] + 2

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
##                                    ID  logFC AveExpr       t   P.Value
## 103                       Pseudomonas -1.976   2.944 -44.706 2.666e-21
## 51              Desulfovibrio et rel. -1.977   3.370 -43.009 5.676e-21
## 76    Lactobacillus plantarum et rel. -2.047   3.964 -25.081 1.958e-16
## 10  Anaerotruncus colihominis et rel. -1.955   4.041 -14.741 4.133e-12
## 18   Bacteroides intestinalis et rel. -1.741   3.047 -12.045 1.515e-10
## 125                       Veillonella -2.026   3.512 -10.818 9.663e-10
## 28   Bryantella formatexigens et rel. -1.734   4.518 -10.756 1.066e-09
## 81       Megasphaera elsdenii et rel. -2.031   3.620  -9.863 4.565e-09
## 49       Coprococcus eutactus et rel. -2.070   4.869  -8.199 8.813e-08
## 60         Eubacterium hallii et rel. -1.835   4.590  -6.339 3.700e-06
##     adj.P.Val      B
## 103 3.466e-19 39.043
## 51  3.690e-19 38.279
## 76  8.484e-15 27.558
## 10  1.343e-10 17.207
## 18  3.939e-09 13.457
## 125 1.979e-08 11.530
## 28  1.979e-08 11.428
## 81  7.418e-08  9.916
## 49  1.273e-06  6.846
## 60  4.810e-05  2.990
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
pvalues.limma <- p.adjust(fit$p.value[, coef.index], method = "fdr")
names(pvalues.limma) <- unname(unlist(fit$genes))
print(sort(pvalues.limma[pvalues.limma < 0.05]))
```

```
##                       Pseudomonas             Desulfovibrio et rel. 
##                         3.466e-19                         3.690e-19 
##   Lactobacillus plantarum et rel. Anaerotruncus colihominis et rel. 
##                         8.484e-15                         1.343e-10 
##  Bacteroides intestinalis et rel.  Bryantella formatexigens et rel. 
##                         3.939e-09                         1.979e-08 
##                       Veillonella      Megasphaera elsdenii et rel. 
##                         1.979e-08                         7.418e-08 
##      Coprococcus eutactus et rel.        Eubacterium hallii et rel. 
##                         1.273e-06                         4.810e-05
```


## Comparison between results from limma and t-test

Order the taxa with t-test for comparison and validation purposes. The
differences are small in this simulated example, but [can be
considerable in real
data](http://www.plosone.org/article/info:doi/10.1371/journal.pone.0012336).


```r
# Compare the two groups with t-test
pvalues.ttest <- c()
for (tax in rownames(hitchip.matrix)) {
    pvalues.ttest[[tax]] <- t.test(hitchip.matrix[tax, g1], hitchip.matrix[tax, 
        g2])$p.value
}
# Multiple testing correction
pvalues.ttest <- p.adjust(pvalues.ttest, method = "fdr")


# Order the taxa based on the p-values
taxa <- rownames(hitchip.matrix)
plot(pvalues.ttest[taxa], pvalues.limma[taxa])
abline(0, 1, lty = 2)
```

![plot of chunk limma-compairson](figure/limma-compairson.png) 

