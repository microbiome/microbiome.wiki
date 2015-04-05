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
```

```
## 
## Attaching package: 'limma'
## 
## The following object is masked from 'package:BiocGenerics':
## 
##     plotMA
```

```r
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
##                                          logFC  AveExpr          t
## Enterococcus                         -1.993060 3.639457 -18.984725
## Staphylococcus                       -1.987411 3.034007 -17.915202
## Sutterella wadsworthia et rel.       -1.911379 3.880271 -15.708770
## Escherichia coli et rel.             -2.233451 3.974374 -12.503740
## Bacteroides intestinalis et rel.     -1.787386 3.046715 -12.045981
## Bryantella formatexigens et rel.     -1.688698 4.517741 -10.745548
## Outgrouping clostridium cluster XIVa -1.607647 4.522179 -10.424691
## Streptococcus mitis et rel.          -1.896266 4.358083  -8.538229
## Dialister                            -1.590073 3.835916  -6.451302
## Clostridium cellulosi et rel.        -1.389375 4.993224  -5.599463
##                                           P.Value    adj.P.Val         B
## Enterococcus                         4.379982e-14 5.693977e-12 22.475525
## Staphylococcus                       1.286608e-13 8.362952e-12 21.389845
## Sutterella wadsworthia et rel.       1.441083e-12 6.244692e-11 18.941680
## Escherichia coli et rel.             8.552334e-11 2.779509e-09 14.771663
## Bacteroides intestinalis et rel.     1.639490e-10 4.262675e-09 14.104498
## Bryantella formatexigens et rel.     1.161546e-09 2.516683e-08 12.094529
## Outgrouping clostridium cluster XIVa 1.933879e-09 3.591489e-08 11.570731
## Streptococcus mitis et rel.          4.921547e-08 7.997513e-07  8.243655
## Dialister                            3.001523e-06 4.335534e-05  4.027652
## Clostridium cellulosi et rel.        1.894202e-05 2.462462e-04  2.148827
```

```r
# Q-Q plot
qqt(fit$t[, coef.index], df = fit$df.residual + fit$df.prior)
abline(0,1)
```

![plot of chunk limma-example](figure/limma-example-1.png) 

```r
# Volcano plot
volcanoplot(fit, coef = coef.index, highlight = coef.index)
```

![plot of chunk limma-example](figure/limma-example-2.png) 

```r
# Adjusted p-values; show all significant ones
pvalues.limma <- p.adjust(fit$p.value[, coef.index], method = "fdr")
names(pvalues.limma) <- unname(unlist(fit$genes))
print(sort(pvalues.limma[pvalues.limma < 0.05]))
```

```
##  [1] 5.693977e-12 8.362952e-12 6.244692e-11 2.779509e-09 4.262675e-09
##  [6] 2.516683e-08 3.591489e-08 7.997513e-07 4.335534e-05 2.462462e-04
## [11] 3.263960e-03 5.800803e-03 7.890524e-03 8.133217e-03 1.733520e-02
## [16] 1.962103e-02 1.975852e-02 1.975852e-02 2.832729e-02 2.832729e-02
## [21] 2.832729e-02 2.832729e-02 2.832729e-02 2.832729e-02 2.832729e-02
## [26] 2.832729e-02 3.511232e-02 4.068461e-02 4.226957e-02 4.484571e-02
## [31] 4.625066e-02 4.625066e-02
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
## Error in plot.window(...): need finite 'ylim' values
```

![plot of chunk limma-compairson](figure/limma-compairson-1.png) 

```r
abline(0,1,lty = 2)
```
