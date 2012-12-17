## Hierarchical clustering

Calculate, visualize, and save hierarchical clustering image. Examples with simulated data; see [read.profiling](reading) for how to read oligo-level data from your selected data directory.


```r
# Load the package
library(microbiome)
```

```
##      Package   
## [1,] "affydata"
##      LibPath                                                          
## [1,] "/Library/Frameworks/R.framework/Versions/2.15/Resources/library"
##      Item       Title                        
## [1,] "Dilution" "AffyBatch instance Dilution"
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
## *          ALLOW_WGCNA_THREADS=24
## *
## *    To set the environment variable in linux bash shell, type 
## *
## *           export ALLOW_WGCNA_THREADS=24
## *
## *     before running R. Other operating systems or shells will
## *     have a similar command to achieve the same aim.
## *
## ==========================================================================
```

```r

# Load simulated oligo-level data:
data.directory <- system.file("extdata", package = "microbiome")
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)

# Hierarchical clustering plot with absolute scale (write into png file)
hc <- calculate.hclust(oligo.matrix.nolog.simulated, method = "complete", metric = "correlation")
plot(hc, hang = -1, main = "Hierarchical clustering (absolute scale)")
```

![plot of chunk clustering-example](figure/clustering-example1.png) 

```r

# Hierarchical clustering plot with log10 scale (write into png file)
hc <- calculate.hclust(log10(oligo.matrix.nolog.simulated), method = "complete", 
    metric = "correlation")
plot(hc, hang = -1, main = "Hierarchical clustering (log10 scale)")
```

![plot of chunk clustering-example](figure/clustering-example2.png) 


## Saving clustering image to a file

The output options include pdf, jpeg, png, tiff, postscript, and emf. Save the file into a file as follows. The examples show how to plot PDF and TIFF output. Modify accordingly to store to the other formats. You can also change the figure dimenions if necessary - the examples increase figure width with sample size:


```r

pdf("myplot.pdf", width = 7, height = 7 * length(hc$order)/20)
plot(hc, hang = -1, main = "Hierarchical clustering (log10 scale)")
dev.off()
```



```r
tiff("myplot.tif", width = 480, height = 480 * length(hc$order)/20)
plot(hc, hang = -1, main = "Hierarchical clustering (log10 scale)")
dev.off()
```


To save in Microsoft format, you can try the following. If you find a
way to tune figure width for emf files kindly let the admins know.


```r
plot(hc, hang = -1, main = "Hierarchical clustering (log10 scale)")
savePlot("myplot.emf", type = "emf")
dev.off()
```

