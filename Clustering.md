## Hierarchical clustering: reproduce profiling script plot 

Examples below with simulated data; see [read.profiling](reading) for how to read data from your own profiling output directory.


```r
# Load the package
library(microbiome)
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
## *  Package WGCNA 1.25.2 loaded.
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

# Load simulated oligo-level data:
data.directory <- system.file("extdata", package = "microbiome")
# or use: data.directory <- 'your.own.path/'

# Read oligo-level data (original scale - no logarithm)
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)

# Hierarchical clustering plot (write into png file)
hc <- calculate.hclust(oligo.matrix.nolog.simulated, method = "complete", metric = "spearman")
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


