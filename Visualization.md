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
```

```
## Logarithmizing the data
```

```r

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

samples <- metadata.simulated$sampleID

age <- metadata.simulated$age

phylotype <- "Actinomycetaceae"

signal <- genus.matrix.log10.simulated[phylotype, samples]
```

```
## Error: subscript out of bounds
```

```r

df <- data.frame(age = age, hitchip = signal)
```

```
## Error: object 'signal' not found
```

```r

p <- vwReg(hitchip ~ age, df, shade = TRUE, mweight = TRUE)
```

```
## Error: undefined columns selected
```

```r
p <- p + xlab("Age (y)") + ylab("HITChip Signal")
```

```
## Error: object 'p' not found
```

```r
p <- p + opts(axis.title.x = theme_text(size = 20), axis.title.y = theme_text(size = 20, 
    angle = 90), axis.text.x = theme_text(size = 20), axis.text.y = theme_text(size = 20))
```

```
## Error: object 'p' not found
```

```r

print(p)
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'print': Error: object 'p' not found
```



### Histogram, density, and latent class estimates


```r
phylotype <- "Leminorella"
vec <- genus.matrix.log10.simulated[phylotype, ]
PhyloPlot(vec, title.text = phylotype, xlab.text = "HITChip signal")
```

```
## Error: could not find function "detect.responses"
```




