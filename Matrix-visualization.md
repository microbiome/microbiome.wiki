### Matrix visualization

Matrix heatmaps:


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

tmp <- PlotMatrix(genus.matrix.log10.simulated, type = "twoway")
```

![plot of chunk matvisu-example](figure/matvisu-example.png) 



Project high-dimensional data on two-dimensional plane by various methods 
including PCA, MDS, Sammons mapping etc. (for visualization purposes):

* project.data

