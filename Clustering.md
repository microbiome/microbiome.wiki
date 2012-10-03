## Hierarchical clustering

Calculate, visualize, and save hierarchical clustering image. Examples with simulated data; see [read.profiling](reading) for how to read oligo-level data from your selected data directory.


```r
# Load the package
library(microbiome)
```

```
##      Package    LibPath                                        Item      
## [1,] "affydata" "/home/lei/R/x86_64-pc-linux-gnu-library/2.15" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
```

```r

# Load simulated oligo-level data:
data.directory <- system.file("extdata/", package = "microbiome")
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)
# Hierarchical clustering plot with absolute scale (write into png file)
hc <- calculate.hclust(oligo.matrix.nolog.simulated, method = "complete", metric = "correlation")
plot(hc, hang = -1, main = "Hierarchical clustering (absolute scale)")
```

![plot of chunk example](figure/example1.png) 

```r
# Hierarchical clustering plot with log10 scale (write into png file)
hc <- calculate.hclust(log10(oligo.matrix.nolog.simulated), method = "complete", 
    metric = "correlation")
plot(hc, hang = -1, main = "Hierarchical clustering (log10 scale)")
```

![plot of chunk example](figure/example2.png) 

