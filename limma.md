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
altered.taxa <- samples(rownames(hitchip.matrix), 10)
```

```
## Error: unused argument(s) (10)
```

```r
hitchip.matrix[altered.taxa, g1] <- hitchip.matrix[altered.taxa, g1] + 2
```

```
## Error: object 'altered.taxa' not found
```

```r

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
##                                   ID   logFC AveExpr      t  P.Value
## 29          Bulleidia moorei et rel.  0.1203   2.350  3.380 0.003034
## 78                       Lactococcus  0.1375   2.178  2.214 0.038854
## 81      Megasphaera elsdenii et rel.  0.4018   2.620  2.167 0.042708
## 59  Eubacterium cylindroides et rel.  0.1954   2.499  1.857 0.078368
## 33 Catenibacterium mitsuokai et rel.  0.1767   2.088  1.575 0.131231
## 76   Lactobacillus plantarum et rel.  0.1210   2.964  1.557 0.135402
## 41  Clostridium orbiscindens et rel.  0.2411   4.161  1.555 0.135999
## 77  Lactobacillus salivarius et rel.  0.1105   2.160  1.405 0.175768
## 11   Anaerovorax odorimutans et rel.  0.2182   3.046  1.400 0.177017
## 34                        Clostridia -0.1102   3.192 -1.381 0.182924
##    adj.P.Val      B
## 29    0.3944 -2.090
## 78    0.9403 -3.636
## 81    0.9403 -3.693
## 59    0.9403 -4.057
## 33    0.9403 -4.358
## 76    0.9403 -4.376
## 41    0.9403 -4.378
## 77    0.9403 -4.523
## 11    0.9403 -4.527
## 34    0.9403 -4.545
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
## named numeric(0)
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

