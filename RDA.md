### RDA analysis and visualization. 


Load the package and example data:


```r
library(microbiome, quietly = TRUE)
```

```
##      Package    LibPath                                        Item      
## [1,] "affydata" "/home/lei/R/x86_64-pc-linux-gnu-library/2.15" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
```

```
## ==========================================================================
## *
## *  Package WGCNA 1.27.1 loaded.
## *
## *    Important note: It appears that your system supports multi-threading,
## *    but it is not enabled within WGCNA in R. 
## *    To allow multi-threading within WGCNA with all available cores, use 
## *
## *          allowWGCNAThreads()
## *
## *    within R. Use disableWGCNAThreads() to disable threading if necessary.
## *    Alternatively, set the following environment variable on your system:
## *
## *          ALLOW_WGCNA_THREADS=<number_of_processors>
## *
## *    for example 
## *
## *          ALLOW_WGCNA_THREADS=12
## *
## *    To set the environment variable in linux bash shell, type 
## *
## *           export ALLOW_WGCNA_THREADS=12
## *
## *     before running R. Other operating systems or shells will
## *     have a similar command to achieve the same aim.
## *
## ==========================================================================
```

```r
data(peerj32)  # From https://peerj.com/articles/32/

# Microbiota profiling data (44 samples x 130 bacteria)
l2 <- peerj32$microbes

# Sample annotations
annot <- peerj32$meta
```


### Standard RDA 

Run standard RDA for microbiota profiles versus timepoint


```r
library(vegan)
rdatest <- rda(l2 ~ annot$time)  # Run RDA
permutest(rdatest)  # RDA Significance test
```

```
## 
## Permutation test for rda 
## 
## Call: rda(formula = l2 ~ annot$time)
## Permutation test for all constrained eigenvalues
## Pseudo-F:	 0.2651 (with 1, 42 Degrees of Freedom)
## Significance:	 1 
## Based on 99 permutations under reduced model.
```


### Controlling for confounding variables


```r
rdatest <- rda(l2 ~ annot$time + Condition(annot$subject))
permutest(rdatest)  # RDA significance test
```

```
## 
## Permutation test for rda 
## 
## Call: rda(formula = l2 ~ annot$time + Condition(annot$subject))
## Permutation test for all constrained eigenvalues
## Pseudo-F:	 0.9226 (with 1, 21 Degrees of Freedom)
## Significance:	 0.53 
## Based on 99 permutations under reduced model.
```

```r

# Including even more confounders (not run): rdatest<-rda(l2~annot$time +
# Condition(annot$subject + annot$sample))
```


### RDA visualization

Visualizing the standard RDA output:


```r
plot(rdatest, choices = c(1, 2), type = "points", pch = 15, scaling = 3, cex = 0.7, 
    col = annot$time)
points(rdatest, choices = c(1, 2), pch = 15, scaling = 3, cex = 0.7, col = annot$time)
pl <- ordihull(rdatest, annot$time, scaling = 3, label = TRUE)
title("RDA with control for subject effect")
```

![plot of chunk rda4](figure/rda4.png) 


### Bagged RDA

Calculate Bagged RDA and visualize the results:


```r
# Modify the group vector into a facor as required by Bagged RDA
y <- factor(annot$time)
names(y) <- rownames(annot)

# Bagged RDA
Bag.res <- Bagged.RDA.Feature.Selection(t(l2), y, sig.thresh = 0.05, nboot = 100)
```

![plot of chunk rda5](figure/rda51.png) 

```r

# Visualize
plot.bagged.RDA(Bag.res, y)
```

![plot of chunk rda5](figure/rda52.png) 


