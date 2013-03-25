
The [microbiome package](https://github.com/microbiome/microbiome) contains handy tools for heatmap visualization and cross-correlating data sets. Tested in Ubuntu with R-2.15.2.


### Load R libraries

Load (and install if needed) the necessary R libraries:


```r
# Install and load the necessary libraries
if (try(library(devtools)) == "try-error") {
    install.packages("devtools")
}
require(devtools, quietly = TRUE)

# Microbiome package, see: https://github.com/microbiome/microbiome
if (try(library(microbiome)) == "try-error") {
    install_github("microbiome", "microbiome", ref = "master")
}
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
require(microbiome, quietly = TRUE)
```


### Get example data

Let us use example data from [Lahti et al. PeerJ 1:e32, 2013](https://peerj.com/articles/32/) to visualize correlations between intestinal bacteria and host metabolism:


```r
# Lipidomic data (44 samples x 389 lipids)
dat1 <- log10(read.csv(system.file("extdata/ProvasI-Lipid.tab", package = "microbiome"), 
    sep = ";"))
# Microbiota data (44 samples x 130 bacteria)
dat2 <- log10(read.csv(system.file("extdata/ProvasI-L2.tab", package = "microbiome"), 
    sep = ";"))
```


### Two-way matrix heatmap

Visualize deviation from the mean (smaller: blue; higher: red) for some random bacteria:


```r
dat <- t(scale(dat2))[1:10, 1:30]
tmp <- microbiome::PlotMatrix(dat, type = "twoway", mar = c(5, 12, 1, 1))
```

![plot of chunk heatmapexample](figure/heatmapexample.png) 


### Cross-correlating data sets

Cross-correlate columns of two data sets. This will return correlations, raw p-values, and q-value estimates (not strictly proper as the comparisons are not independent). Here we use robust biweight midcorrelation ('bicor') from the [WGCNA package](http://labs.genetics.ucla.edu/horvath/CoexpressionNetwork/Rpackages/WGCNA/). Keep only those elements that have at least only one significant correlation (n.signif):


```r
correlations <- microbiome::cross.correlate(dat1, dat2, method = "bicor", mode = "matrix", 
    n.signif = 1, qth = 0.05)
```


Arrange the results in handy table format: 


```r
correlation.table <- microbiome::cmat2table(correlations)
head(correlation.table)
```

```
##              X1                               X2 Correlation   qvalue
## 1219 TG.54.5..1      Ruminococcus.gnavus.et.rel.      0.7208 0.001514
## 1205   TG.52.5.      Ruminococcus.gnavus.et.rel.      0.6996 0.002780
## 1198   TG.50.4.      Ruminococcus.gnavus.et.rel.      0.6852 0.003310
## 751   PC.40.7e.                     Helicobacter     -0.6838 0.003310
## 565   PC.40.7e. Eubacterium.cylindroides.et.rel.     -0.6771 0.003310
## 1218 TG.54.4..1      Ruminococcus.gnavus.et.rel.      0.6768 0.003310
```


### Correlation heatmaps

Rearrange the data and plot the heatmap and mark significant correlations with stars to reproduce microbiota-lipidome heatmap in [this article](https://peerj.com/articles/32/): 


```r
p <- microbiome::correlation.heatmap(correlation.table, "X1", "X2", fill = "Correlation", 
    star = "qvalue", qvalue.threshold = 0.05)
```


```r
print(p)
```

![plot of chunk heatmap-example-stars3](figure/heatmap-example-stars3.png) 



### Heatmaps with ggplot2

The above examples provide handy shortcuts for heatmap visualization. You can also directly modify the ggplot2 routines. This time, let us set q-value threshold also for cell coloring: 


```r
# Order the rows and columns with levels argument if needed:
correlation.table$X1 <- factor(correlation.table$X1, levels = unique(as.character(correlation.table$X1)))
correlation.table$X2 <- factor(correlation.table$X2, levels = unique(as.character(correlation.table$X2)))

# Set black-and-white theme
theme_set(theme_bw())

# Pick only the correlations with q<0.05 Note: this will leave other cells
# empty
subtable <- subset(correlation.table, qvalue < 0.05)

# Arrange the figure
p <- ggplot(subtable, aes(x = X1, y = X2, fill = Correlation))
p <- p + geom_tile()
p <- p + scale_fill_gradientn("Correlation", breaks = seq(from = -1, to = 1, 
    by = 0.2), colours = c("darkblue", "blue", "white", "red", "darkred"), limits = c(-1, 
    1))
p <- p + opts(axis.text.x = theme_text(angle = 90)) + xlab("") + ylab("")

# Mark the most significant cells with stars
p <- p + geom_text(data = subset(correlation.table, qvalue < 0.02), aes(x = X1, 
    y = X2, label = "+"), col = "white", size = 5)
```



```r
print(p)
```

![plot of chunk heatmap-example-starsB](figure/heatmap-example-starsB.png) 



