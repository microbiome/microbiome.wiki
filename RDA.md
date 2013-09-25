### RDA analysis and visualization. 


Load the package and example data:


```r
library(microbiome, quietly = TRUE)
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
## Significance:	 0.41 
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
# Example data
library(microbiome)
data(peerj32)
x <- t(peerj32$microbes)
y <- factor(peerj32$meta$time)
names(y) <- rownames(peerj32$meta)

# Bagged RDA
Bag.res <- Bagged.RDA.Feature.Selection(x, y, sig.thresh = 0.05, nboot = 100)
```

```
## [1] 130.0000   0.4773
## [1] 129.0000   0.4773
## [1] 128.0   0.5
## [1] 127.0000   0.4773
## [1] 126.0000   0.4545
## [1] 125.0000   0.4545
## [1] 124.0000   0.4545
## [1] 123.0000   0.4318
## [1] 122.0000   0.4773
## [1] 121.0000   0.4545
## [1] 120.0000   0.4773
## [1] 119.0000   0.4545
## [1] 118.0000   0.4545
## [1] 117.0000   0.4545
## [1] 116.0000   0.4545
## [1] 115.0000   0.4545
## [1] 114.0000   0.4091
## [1] 113.0000   0.4545
## [1] 112.0000   0.4545
## [1] 111.0000   0.4318
## [1] 110.0000   0.4545
## [1] 109.0000   0.3636
## [1] 108.0000   0.4545
## [1] 107.0000   0.4545
## [1] 106.0000   0.4545
## [1] 105.0000   0.4318
## [1] 104.000   0.556
## [1] 103.0000   0.4545
## [1] 102.0000   0.4545
## [1] 101.0000   0.4545
## [1] 100.0000   0.4545
## [1] 99.0000  0.4545
## [1] 98.0000  0.4545
## [1] 97.0000  0.4545
## [1] 96.0000  0.4545
## [1] 95.0000  0.4545
## [1] 94.0000  0.4545
## [1] 93.0000  0.4545
## [1] 92.0000  0.4545
## [1] 91.0000  0.4545
## [1] 90.0000  0.5529
## [1] 89.0000  0.4545
## [1] 88.0000  0.4545
## [1] 87.0000  0.4545
## [1] 86.0000  0.4545
## [1] 85.0000  0.4318
## [1] 84.0000  0.4545
## [1] 83.0000  0.4545
## [1] 82.0000  0.4545
## [1] 81.0000  0.4318
## [1] 80.0000  0.4318
## [1] 79.0000  0.4545
## [1] 78.0000  0.4318
## [1] 77.0000  0.4545
## [1] 76.0000  0.4545
## [1] 75.0000  0.4545
## [1] 74.0000  0.4545
## [1] 73.0000  0.4545
## [1] 72.0000  0.4545
## [1] 71.0000  0.4545
## [1] 70.0000  0.4545
## [1] 69.0000  0.4545
## [1] 68.0000  0.4545
## [1] 67.0000  0.4773
## [1] 66.0000  0.4545
## [1] 65.0000  0.4773
## [1] 64.0000  0.4773
## [1] 63.0000  0.5437
## [1] 62.0000  0.4773
## [1] 61.0000  0.4773
## [1] 60.0000  0.4545
## [1] 59.0000  0.4773
## [1] 58.0000  0.4773
## [1] 57.0000  0.4773
## [1] 56.0000  0.4318
## [1] 55.0000  0.4318
## [1] 54.0000  0.5472
## [1] 53.0000  0.4545
## [1] 52.0000  0.4545
## [1] 51.0000  0.5485
## [1] 50.0000  0.4318
## [1] 49.0  0.5
## [1] 48.0000  0.4318
## [1] 47.0000  0.5437
## [1] 46.0000  0.4773
## [1] 45.0000  0.4773
## [1] 44.0  0.5
## [1] 43.0000  0.5482
## [1] 42.0000  0.4545
## [1] 41.0000  0.4773
## [1] 40.0000  0.4545
## [1] 39.0000  0.4091
## [1] 38.0000  0.4545
## [1] 37.0000  0.4318
## [1] 36.0000  0.4545
## [1] 35.0000  0.4545
## [1] 34.0000  0.4545
## [1] 33.0000  0.4545
## [1] 32.0000  0.4545
## [1] 31.0000  0.4545
## [1] 30.0000  0.4545
## [1] 29.0000  0.4545
## [1] 28.0000  0.4545
## [1] 27.0000  0.4545
## [1] 26.0000  0.4545
## [1] 25.0000  0.4545
## [1] 24.0000  0.4545
## [1] 23.0000  0.4545
## [1] 22.0000  0.5377
## [1] 21.0000  0.4545
## [1] 20.0000  0.4545
## [1] 19.0000  0.4545
## [1] 18.0000  0.4545
## [1] 17.0000  0.5397
## [1] 16.000  0.547
## [1] 15.0000  0.4773
## [1] 14.0000  0.5476
## [1] 13.0  0.5
## [1] 12.0000  0.4773
## [1] 11.0  0.5
## [1] 10.0000  0.4318
## [1] 9.0000 0.3864
## [1] 8.0000 0.4091
## [1] 7.0000 0.3409
## [1] 6.0000 0.3927
## [1] 5.0000 0.3864
## [1] 4.0000 0.4091
## [1] 3.0000 0.4318
## [1] 2.0000 0.4108
```

![plot of chunk rda5](figure/rda51.png) 

```r

# Visualize
plot.bagged.RDA(Bag.res, y)
```

![plot of chunk rda5](figure/rda52.png) 


