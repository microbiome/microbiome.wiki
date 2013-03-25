
The [microbiome package](https://github.com/microbiome/microbiome) contains handy tools for heatmap visualization and cross-correlating data sets. Tested in Ubuntu with R-2.15.2.


### Load R libraries

Load (and install if needed) the necessary R libraries:


```r
# Install and load the necessary libraries if (try(library(devtools)) ==
# 'try-error') {install.packages('devtools')}
suppressPackageStartupMessages(library(devtools, quietly = TRUE, verbose = FALSE))

# Microbiome package, see: https://github.com/microbiome/microbiome
# install_github('microbiome', 'microbiome', ref = 'master')
suppressPackageStartupMessages(library(microbiome, quietly = TRUE, verbose = FALSE))
```

```
##      Package    LibPath                                Item      
## [1,] "affydata" "/home/antagomir/bin/R-2.15.2/library" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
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

Cross-correlate columns of two data sets. This will return correlations, raw p-values, and q-value estimates (not strictly proper as the comparisons are not independent). Here we use robust biweight midcorrelation ('bicor') from the [WGCNA package](http://labs.genetics.ucla.edu/horvath/CoexpressionNetwork/Rpackages/WGCNA/):


```r
correlations <- microbiome::cross.correlate(dat1, dat2, method = "bicor", mode = "matrix")
```


Arrange the results in handy table format: 


```r
correlation.table <- microbiome::cmat2table(correlations)
```

```
## Error: Non-numeric argument to mathematical function
```

```r
head(correlation.table)
```

```
## Error: object 'correlation.table' not found
```


### Correlation heatmaps

Rearrange the data and plot the heatmap and mark significant correlations with stars to reproduce microbiota-lipidome heatmap in [this article](https://peerj.com/articles/32/): 


```r
p <- microbiome::correlation.heatmap(correlation.table, "X1", "X2", fill = "Correlation", 
    star = "qvalue", qvalue.threshold = 0.05)
```

```
## Error: object 'correlation.table' not found
```


```r
print(p)
```

```
## Error: object 'p' not found
```



### Heatmaps with ggplot2

The above examples provide handy shortcuts for heatmap visualization. You can also directly modify the ggplot2 routines. This time, let us set q-value threshold also for cell coloring: 


```r
# Order the rows and columns according to levels argument:
correlation.table$X1 <- factor(correlation.table$X1, levels = unique(as.character(correlation.table$X1)))
```

```
## Error: object 'correlation.table' not found
```

```r
correlation.table$X2 <- factor(correlation.table$X2, levels = unique(as.character(correlation.table$X2)))
```

```
## Error: object 'correlation.table' not found
```

```r

# Plot the image
theme_set(theme_bw())
subtable <- subset(correlation.table, qvalue < 0.2)
```

```
## Error: object 'correlation.table' not found
```

```r
p <- ggplot(subtable, aes(x = X1, y = X2, fill = Correlation))
```

```
## Error: object 'subtable' not found
```

```r
p <- p + geom_tile()
```

```
## Error: object 'p' not found
```

```r
p <- p + scale_fill_gradientn("Correlation", breaks = seq(from = -1, to = 1, 
    by = 0.2), colours = c("darkblue", "blue", "white", "red", "darkred"), limits = c(-1, 
    1))
```

```
## Error: object 'p' not found
```

```r
p <- p + xlab("") + ylab("")
```

```
## Error: object 'p' not found
```

```r

# Mark significant cells with stars
p <- p + opts(axis.text.x = theme_text(angle = 90))
```

```
## Error: object 'p' not found
```

```r
p <- p + geom_text(data = subset(correlation.table, qvalue < 0.05), aes(x = X1, 
    y = X2, label = "+"), col = "white", size = 5)
```

```
## Error: object 'p' not found
```



```r
print(p)
```

```
## Error: object 'p' not found
```



