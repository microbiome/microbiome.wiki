### Limma analysis

Example of limma analysis with simulated random data. For further details, see [limma homepage](http://bioinf.wehi.edu.au/limma/) and [limma User's guide](http://www.lcg.unam.mx/~lcollado/R/resources/limma-usersguide.pdf). For discussion on why limma is preferred over t-test, see [this article](http://www.plosone.org/article/info:doi/10.1371/journal.pone.0012336).



```r
# Get example data
library(microbiome, quietly = TRUE)

# Define here your own HITChip data folder
#data.directory <- system.file("extdata", package = "microbiome")
data.directory <- "~/R/x86_64-pc-linux-gnu-library/3.0/microbiome/extdata"

# Read HITChip data
hitchip.matrix <- read.profiling(level = "L2", 
                       data.dir = data.directory, log10 = TRUE)
```

```
## Reading ~/R/x86_64-pc-linux-gnu-library/3.0/microbiome/extdata/L2-frpa.tab
## Logarithmizing the data
```

```r
# Define two random groups for demonstration purpose
g1 <- sample(colnames(hitchip.matrix), 10)
g2 <- setdiff(colnames(hitchip.matrix), g1)
# Modify hitchip matrix so that there are a few significant differences
altered.taxa <- sample(rownames(hitchip.matrix), 10)
hitchip.matrix[altered.taxa, g1] <- hitchip.matrix[altered.taxa, g1] + 2

# Compare the two groups with limma
library(limma)

# Prepare the design matrix which states the groups for each sample
# in the hitchip.matrix
design <- cbind(intercept=1, Grp2vs1=c(rep(0, length(g1)), rep(1, length(g2))))
rownames(design) <- c(g1, g2)
design <- design[colnames(hitchip.matrix), ]

# NOTE: results and p-values are given for all groupings in the design matrix
# Now focus on the second grouping ie. pairwise comparison
coef.index <- 2
     
# Fit the limma model
fit <- lmFit(hitchip.matrix, design)
fit <- eBayes(fit)

# Summarise or plot the results
topTable(fit, coef = coef.index)
```

```
##                                        logFC AveExpr       t   P.Value
## Corynebacterium                       -1.972   3.142 -43.557 4.786e-21
## Peptostreptococcus anaerobius et rel. -2.004   2.688 -42.592 7.404e-21
## Lactobacillus plantarum et rel.       -1.999   3.964 -24.243 3.953e-16
## Sutterella wadsworthia et rel.        -2.068   3.880 -16.868 3.627e-13
## Uncultured Mollicutes                 -2.110   3.977 -11.872 2.003e-10
## Clostridium nexile et rel.            -2.092   4.437 -11.447 3.766e-10
## Serratia                              -1.826   2.870 -10.744 1.112e-09
## Megasphaera elsdenii et rel.          -2.054   3.620  -9.976 3.858e-09
## Streptococcus mitis et rel.           -1.824   4.358  -8.305 7.332e-08
## Uncultured Clostridiales I            -2.008   4.515  -7.456 3.757e-07
##                                       adj.P.Val      B
## Corynebacterium                       4.812e-19 38.460
## Peptostreptococcus anaerobius et rel. 4.812e-19 38.020
## Lactobacillus plantarum et rel.       1.713e-14 26.854
## Sutterella wadsworthia et rel.        1.179e-11 19.767
## Uncultured Mollicutes                 5.207e-09 13.194
## Clostridium nexile et rel.            8.159e-09 12.537
## Serratia                              2.065e-08 11.411
## Megasphaera elsdenii et rel.          6.269e-08 10.118
## Streptococcus mitis et rel.           1.059e-06  7.064
## Uncultured Clostridiales I            4.885e-06  5.374
```

```r
# Q-Q plot
qqt(fit$t[, coef.index], df = fit$df.residual + fit$df.prior)
abline(0,1)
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
##  [1] 4.812e-19 4.812e-19 1.713e-14 1.179e-11 5.207e-09 8.159e-09 2.065e-08
##  [8] 6.269e-08 1.059e-06 4.885e-06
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
  pvalues.ttest[[tax]] <- t.test(hitchip.matrix[tax, g1], hitchip.matrix[tax, g2])$p.value
}
# Multiple testing correction
pvalues.ttest <- p.adjust(pvalues.ttest, method = "fdr")


# Order the taxa based on the p-values
taxa <- rownames(hitchip.matrix)
plot(pvalues.ttest[taxa], pvalues.limma[taxa])
```

```
## Error: need finite 'ylim' values
```

![plot of chunk limma-compairson](figure/limma-compairson.png) 

```r
abline(0,1,lty = 2)
```
