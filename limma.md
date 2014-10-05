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
<<<<<<< HEAD
##                                     logFC AveExpr       t   P.Value
## Clostridium thermocellum et rel.   -1.966   2.641 -50.174 2.936e-22
## Megamonas hypermegale et rel.      -1.972   3.109 -48.124 6.636e-22
## Helicobacter                       -1.952   3.339 -45.745 1.786e-21
## Propionibacterium                  -1.915   3.203 -34.478 4.389e-19
## Enterobacter aerogenes et rel.     -1.820   3.788 -23.663 6.150e-16
## Clostridium symbiosum et rel.      -2.397   4.915 -14.802 3.913e-12
## Parabacteroides distasonis et rel. -2.519   4.160 -12.531 7.701e-11
## Veillonella                        -1.723   3.512  -9.752 5.575e-09
## Ruminococcus obeum et rel.         -2.103   5.535  -9.668 6.417e-09
## Megasphaera elsdenii et rel.       -1.630   3.620  -8.646 3.884e-08
##                                    adj.P.Val      B
## Clostridium thermocellum et rel.   3.816e-20 41.260
## Megamonas hypermegale et rel.      4.313e-20 40.442
## Helicobacter                       7.741e-20 39.444
## Propionibacterium                  1.427e-17 33.839
## Enterobacter aerogenes et rel.     1.599e-14 26.358
## Clostridium symbiosum et rel.      8.478e-11 17.247
## Parabacteroides distasonis et rel. 1.430e-09 14.144
## Veillonella                        9.059e-08  9.690
## Ruminococcus obeum et rel.         9.269e-08  9.544
## Megasphaera elsdenii et rel.       5.049e-07  7.675
=======
##                                logFC AveExpr      t   P.Value adj.P.Val
## Xanthomonadaceae              -2.030   3.040 -47.80 7.576e-22 5.801e-20
## Corynebacterium               -2.059   3.142 -47.40 8.924e-22 5.801e-20
## Aeromonas                     -2.005   2.694 -43.94 3.915e-21 1.696e-19
## Bacillus                      -2.053   3.176 -43.25 5.337e-21 1.735e-19
## Haemophilus                   -2.103   2.988 -34.28 4.902e-19 1.275e-17
## Lactococcus                   -1.944   3.178 -28.50 1.742e-17 3.774e-16
## Prevotella ruminicola et rel. -1.958   3.070 -24.98 2.181e-16 4.051e-15
## Escherichia coli et rel.      -2.330   3.974 -13.65 1.678e-11 2.727e-10
## Akkermansia                   -2.025   4.339 -12.61 6.898e-11 9.964e-10
## Bacteroides stercoris et rel. -1.784   3.809 -11.80 2.195e-10 2.853e-09
##                                   B
## Xanthomonadaceae              40.31
## Corynebacterium               40.14
## Aeromonas                     38.65
## Bacillus                      38.34
## Haemophilus                   33.73
## Lactococcus                   30.05
## Prevotella ruminicola et rel. 27.44
## Escherichia coli et rel.      15.74
## Akkermansia                   14.26
## Bacteroides stercoris et rel. 13.06
>>>>>>> 19a59384b85504870f957ca3ff3e9be41803e8fc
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
<<<<<<< HEAD
##  [1] 3.816e-20 4.313e-20 7.741e-20 1.427e-17 1.599e-14 8.478e-11 1.430e-09
##  [8] 9.059e-08 9.269e-08 5.049e-07 2.150e-02
=======
##  [1] 5.801e-20 5.801e-20 1.696e-19 1.735e-19 1.275e-17 3.774e-16 4.051e-15
##  [8] 2.727e-10 9.964e-10 2.853e-09 3.248e-02 3.248e-02
>>>>>>> 19a59384b85504870f957ca3ff3e9be41803e8fc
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
