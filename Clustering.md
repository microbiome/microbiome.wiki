## Hierarchical clustering: reproduce profiling script plot 

Examples below with simulated data; see [read.profiling](reading) for how to read data from your own profiling output directory.


```r
# Load the package
library(microbiome, quietly = TRUE)  

# Load simulated oligo-level data:
data.directory <- system.file("extdata", package = "microbiome")
# or use: data.directory <- "your.own.path/"

# Read oligo-level data
mydata <- read.profiling(level = "oligo", data.dir = data.directory, log10 = TRUE)  

# Hierarchical clustering plot (write into png file)
metric <- "pearson" # note: use log10 with Pearson!
hc <- calculate.hclust(mydata, method = "complete", metric = metric)
plot(hc, hang=-1, main = paste("Hierarchical clustering (", metric, ")", sep = ""), las = 1, xlab = "")
```

![plot of chunk clustering-example](figure/clustering-example-1.png) 

## Cluster significance testing

Cluster significance can be assessed with bootstrap resampling of the
original data. Here, perform R = 1000 bootstrap iterations and return
significant classes with at least 2 members and correlation higher
than specified. Only significant clusters with the given p-value
threshold are returned; p-values are corrected for multiple testing
with Benjamini-Hochberg method.


```r
significant.clusters <- hclust.significance(t(mydata), R = 1e3, min.size = 2, corr.th = 0.5, metric = "pearson", pvalue.threshold = 0.05) 
```

```
## Error in eval(expr, envir, enclos): could not find function "hclust.significance"
```


## Picking all groups that are higher than threshold (including nested groups)

To retrieve all clusters that exceed a given threshold, including nested groups, use:


```r
all.clusters <- get.hclust.groups(mydata, corr.th = 0.8, recursive = TRUE, min.size = 2, metric = "pearson") 
```

## Bimodality quantification

Calculate coefficients of bimodality (used in [Shade et
al.](http://mbio.asm.org/content/5/4/e01371-14)) for taxa in an
example data set, and plot the taxa with the lowest and highest score:


```r
library(microbiome)
data(peerj32); 
mydata <- t(peerj32$microbes)
bs <- apply(mydata, 1, coefficient.of.bimodality)
unimodal <- names(which.min(bs))
bimodal <- names(which.max(bs))
par(mfrow = c(1,2))
plot(density(mydata[unimodal,]), main = unimodal)
plot(density(mydata[bimodal,]), main = bimodal)
```

![plot of chunk bimodality](figure/bimodality-1.png) 

## Save clustering image to a file

Save in PDF:


```r
pdf("myplot.pdf", width = 7, height = 7 * length(hc$order)/20)
plot(hc, hang=-1, main = "Hierarchical clustering")
dev.off()
```

Save in TIFF:


```r
tiff("myplot.tif", width = 480, height = 480 * length(hc$order)/20)
plot(hc, hang=-1, main = "Hierarchical clustering")
dev.off()
```

To save in Microsoft EMF format, try the following. If you find a
way to tune figure width for emf files kindly let the admins know.


```r
plot(hc, hang=-1, main = "Hierarchical clustering")
savePlot("myplot.emf", type = "emf")
dev.off()
```

