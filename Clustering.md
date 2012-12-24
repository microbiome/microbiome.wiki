## Hierarchical clustering

Calculate, visualize, and save hierarchical clustering image. Examples with simulated data; see [read.profiling](reading) for how to read oligo-level data from your selected data directory.


```r
# Load the package
library(microbiome)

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

