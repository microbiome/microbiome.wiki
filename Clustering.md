## Hierarchical clustering: reproduce profiling script plot 

Examples below with simulated data; see [read.profiling](reading) for how to read data from your own profiling output directory.


```r
# Load the package
library(microbiome, quietly = TRUE)
```

```
##      Package    LibPath                                        Item      
## [1,] "affydata" "/home/lei/R/x86_64-pc-linux-gnu-library/2.15" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
```

```
## ==========================================================================
## *
## *  Package WGCNA 1.26 loaded.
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
## *          ALLOW_WGCNA_THREADS=12
## *
## *    To set the environment variable in linux bash shell, type 
## *
## *           export ALLOW_WGCNA_THREADS=12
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

# Read oligo-level data
mydata <- read.profiling(level = "oligo", data.dir = data.directory, log10 = TRUE)

# Hierarchical clustering plot (write into png file)
metric <- "pearson"  # note: use log10 with Pearson!
hc <- calculate.hclust(mydata, method = "complete", metric = metric)
plot(hc, hang = -1, main = paste("Hierarchical clustering (", metric, ")", sep = ""), 
    las = 1, xlab = "")
```

![plot of chunk clustering-example](figure/clustering-example.png) 


## Picking all groups that are higher than threshold (including nested groups)

To retrieve all clusters that exceed a given threshold, including nested groups, use:


```r
all.clusters <- get.hclust.groups(mydata, corth = 0.5, recursive = TRUE, min.size = 2, 
    metric = "pearson")
```

```
## Error: unused argument(s) (corth = 0.5)
```


## Cluster significance testing

Cluster significance can be assessed with bootstrap resampling of the
original data. Here, perform R = 1000 bootstrap iterations and return
significant classes with at least 2 members and correlation higher
than specified. Only significant clusters with the given p-value
threshold are returned; p-values are corrected for multiple testing
with Benjamini-Hochberg method.


```r
significant.clusters <- hclust.significance(t(mydata), R = 1000, min.size = 2, 
    corr.th = 0.5, metric = "pearson", pvalue.threshold = 0.05)
```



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


