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
##                                       ID  logFC AveExpr       t   P.Value
## 130                     Yersinia et rel. -1.987   3.276 -45.592 1.885e-21
## 15                             Atopobium -2.074   2.996 -44.680 2.797e-21
## 1                       Actinomycetaceae -1.991   3.007 -26.945 5.078e-17
## 93             Peptococcus niger et rel. -2.131   3.393 -24.222 3.910e-16
## 56                          Enterococcus -1.800   3.639 -18.909 4.239e-14
## 71        Klebisiella pneumoniae et rel. -1.875   3.579 -17.821 1.282e-13
## 89  Outgrouping clostridium cluster XIVa -2.288   4.522 -13.831 1.326e-11
## 84        Mitsuokella multiacida et rel. -1.866   3.192 -11.766 2.308e-10
## 113          Streptococcus bovis et rel. -1.713   4.775  -6.479 2.757e-06
## 24          Bacteroides vulgatus et rel. -2.037   4.843  -5.897 9.638e-06
##     adj.P.Val      B
## 130 1.818e-19 39.394
## 15  1.818e-19 38.996
## 1   2.200e-15 28.958
## 93  1.271e-14 26.845
## 56  1.102e-12 21.978
## 71  2.777e-12 20.827
## 89  2.462e-10 15.997
## 84  3.750e-09 13.023
## 113 3.982e-05  3.296
## 24  1.253e-04  2.011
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
##                            Atopobium                     Yersinia et rel. 
##                            1.818e-19                            1.818e-19 
##                     Actinomycetaceae            Peptococcus niger et rel. 
##                            2.200e-15                            1.271e-14 
##                         Enterococcus       Klebisiella pneumoniae et rel. 
##                            1.102e-12                            2.777e-12 
## Outgrouping clostridium cluster XIVa       Mitsuokella multiacida et rel. 
##                            2.462e-10                            3.750e-09 
##          Streptococcus bovis et rel.         Bacteroides vulgatus et rel. 
##                            3.982e-05                            1.253e-04
```


### Comparison between limma and t-test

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

