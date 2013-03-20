## Hierarchical clustering: reproduce profiling script plot 

Examples below with simulated data; see [read.profiling](reading) for how to read data from your own profiling output directory.


```r
# Load the package
library(microbiome, quietly = TRUE)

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


