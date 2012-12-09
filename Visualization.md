### Clustering

[Hierarchical clustering](clustering)  
[Heatmaps](heatmap)  
[Interactive motionchart](motionchart)  
[Histograms, Clusters](LatentClassAnalysis)  


### Data projections

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes; see help(project.data) for details):  


```r
library(microbiome)
data.directory <- system.file("extdata", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)

# Note: transpose the data matrix into samples x features
proj <- project.data(t(genus.matrix.log10.simulated), type = "MDS.nonmetric")
```

```
## initial  value 15.632295 
## iter   5 value 12.895757
## iter  10 value 11.421017
## iter  15 value 11.072375
## iter  15 value 11.064577
## iter  20 value 10.139051
## iter  25 value 9.781502
## final  value 9.705087 
## converged
```

```r

# Plot the projection
library(ggplot2)
theme_set(theme_bw(15))
ggplot(aes(x = Comp.1, y = Comp.2), data = proj) + geom_point()
```

![plot of chunk visu-example](figure/visu-example.png) 

```r

```

```r
# Plot the projection with sample names
ggplot(aes(x = Comp.1, y = Comp.2, label = rownames(proj)), data = proj) + geom_text()
```

![plot of chunk visu-example2](figure/visu-example2.png) 



### Plotting trends

Plot subject age versus phylotype abundance with smoothed confidence intervals:


```r
library(microbiome)
N <- 250
df <- data.frame(age = sort(runif(N, 0, 100)), hitchip = rnorm(N))
p <- vwReg(hitchip ~ age, df, shade = TRUE, mweight = TRUE, verbose = FALSE)
p <- p + xlab("Age (y)") + ylab("HITChip Signal")
print(p)
```

![plot of chunk visu-example3](figure/visu-example3.png) 



