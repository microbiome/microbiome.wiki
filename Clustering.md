## Hierarchical clustering: reproduce profiling script plot 

Examples below with simulated data; see [read.profiling](reading) for how to read data from your own profiling output directory.


```r
# Load the package
library(microbiome)

# Load simulated oligo-level data:
data.directory <- system.file("extdata", package = "microbiome")
# or use: data.directory <- 'your.own.path/'

# Read oligo-level data (original scale - no logarithm)
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)

# Hierarchical clustering plot (write into png file)
hc <- calculate.hclust(oligo.matrix.nolog.simulated, method = "complete", metric = "correlation")
plot(hc, hang = -1, main = "Hierarchical clustering (absolute scale)")
```

![plot of chunk clustering-example](figure/clustering-example.png) 


## Save clustering image to a file

Save in PDF:


```r
pdf("myplot.pdf", width = 7, height = 7 * length(hc$order)/20)
plot(hc, hang = -1, main = "Hierarchical clustering")
dev.off()
```


Save in TIFF:


```r
tiff("myplot.tif", width = 480, height = 480 * length(hc$order)/20)
plot(hc, hang = -1, main = "Hierarchical clustering")
dev.off()
```


To save in Microsoft EMF format, try the following. If you find a
way to tune figure width for emf files kindly let the admins know.


```r
plot(hc, hang = -1, main = "Hierarchical clustering")
savePlot("myplot.emf", type = "emf")
dev.off()
```


