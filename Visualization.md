### Clustering

[Hierarchical clustering](clustering)  
[Heatmaps](heatmap)  
[Interactive motionchart](motionchart)  

### Data projections

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes; see help(project.data) for details):  


```r
library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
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
ggplot(aes(x = Comp.1, y = Comp.2), data = proj) + geom_point()
```

![plot of chunk visu-example](figure/visu-example1.png) 

```r

# Plot the projection with sample names
plot(proj)
text(labels = rownames(proj), x = proj$Comp.1, y = proj$Comp.2)
```

![plot of chunk visu-example](figure/visu-example2.png) 



### Plotting trends

Plot subject age versus phylotype abundance with smoothed confidence intervals:


```r
library(microbiome)

data.directory <- system.file("extdata/", package = "microbiome")
metadata.example.file <- paste(data.directory, "/metadata.tab", sep = "")
metadata.simulated <- read.csv(metadata.example.file, sep = "\t", as.is = TRUE)

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "nmf", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Logarithmizing the data
```

```r

samples <- metadata.simulated$sampleID

age <- metadata.simulated$age

phylotype <- "Actinomycetaceae"

signal <- genus.matrix.log10.simulated[phylotype, samples]

df <- data.frame(age = age, hitchip = signal)

p <- vwReg(hitchip ~ age, df, shade = TRUE, mweight = TRUE)
```

```
## [1] "Computing boostrapped smoothers ..."
```

```
## Attaching package: 'reshape2'
```

```
## The following object(s) are masked from 'package:reshape':
## 
## colsplit, melt, recast
```

```
## [1] "ggplot prints the figure ..."
## [1] "Computing density estimates for each vertical cut ..."
##   |                                                                         |                                                                 |   0%  |                                                                         |=                                                                |   2%  |                                                                         |==                                                               |   3%  |                                                                         |===                                                              |   5%  |                                                                         |====                                                             |   7%  |                                                                         |=====                                                            |   8%  |                                                                         |======                                                           |  10%  |                                                                         |========                                                         |  12%  |                                                                         |=========                                                        |  13%  |                                                                         |==========                                                       |  15%  |                                                                         |===========                                                      |  17%  |                                                                         |============                                                     |  18%  |                                                                         |=============                                                    |  20%  |                                                                         |==============                                                   |  22%  |                                                                         |===============                                                  |  23%  |                                                                         |================                                                 |  25%  |                                                                         |=================                                                |  27%  |                                                                         |==================                                               |  28%  |                                                                         |====================                                             |  30%  |                                                                         |=====================                                            |  32%  |                                                                         |======================                                           |  33%  |                                                                         |=======================                                          |  35%  |                                                                         |========================                                         |  37%  |                                                                         |=========================                                        |  38%  |                                                                         |==========================                                       |  40%  |                                                                         |===========================                                      |  42%  |                                                                         |============================                                     |  43%  |                                                                         |=============================                                    |  45%  |                                                                         |==============================                                   |  47%  |                                                                         |===============================                                  |  48%  |                                                                         |================================                                 |  50%  |                                                                         |==================================                               |  52%  |                                                                         |===================================                              |  53%  |                                                                         |====================================                             |  55%  |                                                                         |=====================================                            |  57%  |                                                                         |======================================                           |  58%  |                                                                         |=======================================                          |  60%  |                                                                         |========================================                         |  62%  |                                                                         |=========================================                        |  63%  |                                                                         |==========================================                       |  65%  |                                                                         |===========================================                      |  67%  |                                                                         |============================================                     |  68%  |                                                                         |==============================================                   |  70%  |                                                                         |===============================================                  |  72%  |                                                                         |================================================                 |  73%  |                                                                         |=================================================                |  75%  |                                                                         |==================================================               |  77%  |                                                                         |===================================================              |  78%  |                                                                         |====================================================             |  80%  |                                                                         |=====================================================            |  82%  |                                                                         |======================================================           |  83%  |                                                                         |=======================================================          |  85%  |                                                                         |========================================================         |  87%  |                                                                         |=========================================================        |  88%  |                                                                         |==========================================================       |  90%  |                                                                         |============================================================     |  92%  |                                                                         |=============================================================    |  93%  |                                                                         |==============================================================   |  95%  |                                                                         |===============================================================  |  97%  |                                                                         |================================================================ |  98%  |                                                                         |=================================================================| 100%
```

```r
p <- p + xlab("Age (y)") + ylab("HITChip Signal")
p <- p + opts(axis.title.x = theme_text(size = 20), axis.title.y = theme_text(size = 20, 
    angle = 90), axis.text.x = theme_text(size = 20), axis.text.y = theme_text(size = 20))
```

```
## Warning: 'opts' is deprecated. Use 'theme' instead. See help("Deprecated")
```

```
## Warning: 'theme_text' is deprecated. Use 'element_text' instead. See
## help("Deprecated")
```

```
## Warning: 'theme_text' is deprecated. Use 'element_text' instead. See
## help("Deprecated")
```

```
## Warning: 'theme_text' is deprecated. Use 'element_text' instead. See
## help("Deprecated")
```

```
## Warning: 'theme_text' is deprecated. Use 'element_text' instead. See
## help("Deprecated")
```

```r

print(p)
```

![plot of chunk visu-example2](figure/visu-example2.png) 



### Histogram, density, and latent class estimates


```r
phylotype <- "Leminorella"
vec <- genus.matrix.log10.simulated[phylotype, ]
PhyloPlot(vec, title.text = phylotype, xlab.text = "HITChip signal")
```

```
## Error: could not find function "detect.responses"
```




