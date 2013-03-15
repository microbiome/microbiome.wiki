### Matrix visualization

Matrix heatmaps:


```r
library(microbiome)

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/L2-frpa.tab
```

```
## Warning: cannot open file
## '/home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/L2-frpa.tab':
## No such file or directory
```

```
## Error: cannot open the connection
```

```r

tmp <- PlotMatrix(genus.matrix.log10.simulated, type = "twoway")
```

```
## Error: object 'genus.matrix.log10.simulated' not found
```



Project high-dimensional data on two-dimensional plane by various methods 
including PCA, MDS, Sammons mapping etc. (for visualization purposes):

* project.data

