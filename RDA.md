## RDA analysis and visualization. 


Load the package and example data:


```r
library(microbiome, quietly = TRUE)
```

```
##      Package    LibPath                                Item      
## [1,] "affydata" "/home/antagomir/bin/R-2.15.2/library" "Dilution"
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
## *          ALLOW_WGCNA_THREADS=4
## *
## *    To set the environment variable in linux bash shell, type 
## *
## *           export ALLOW_WGCNA_THREADS=4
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


Run standard RDA for microbiota profiles versus timepoint:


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


Additionally control for subject effect (subject is a confounding variable):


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
## Significance:	 0.44 
## Based on 99 permutations under reduced model.
```

```r

# Including even more confounders (not run): rdatest<-rda(l2~annot$time +
# Condition(annot$subject + annot$sample))
```



RDA visualization:


```r
plot(rdatest, choices = c(1, 2), type = "points", pch = 15, scaling = 3, cex = 0.7, 
    col = annot$time)
points(rdatest, choices = c(1, 2), , pch = 15, scaling = 3, cex = 0.7, col = diet)
```

```
## Error: object 'diet' not found
```

```r
pl <- ordihull(rdatest, diet, scaling = 3, label = TRUE)
```

```
## Error: object 'diet' not found
```

```r
title("RDA with control for subject effect")
```

![plot of chunk rda4](figure/rda4.png) 


