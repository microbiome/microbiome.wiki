Reproducible examples on heatmap visualization in R. Tested in Linux with R-2.15.2.


### Load R libraries

Load (and install if needed) the necessary R libraries:


```r
# Install and load the necessary libraries
if (try(library(devtools)) == "try-error") {
    install.packages("devtools")
}
```

```
## Warning: the condition has length > 1 and only the first element will be
## used
```

```r
library(devtools, quietly = TRUE)

# Microbiome package, see: https://github.com/microbiome/microbiome
install_github("microbiome", "microbiome", ref = "master")
library(microbiome, quietly = TRUE)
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


### Get example data

Download example data from [Lahti et al. PeerJ 1:e32, 2013](https://peerj.com/articles/32/) to visualize correlations between intestinal bacteria and host metabolism.


```r
dat1 <- log10(read.csv(system.file("extdata/ProvasI-Lipid.tab", package = "microbiome"), 
    sep = ";"))
dat2 <- log10(read.csv(system.file("extdata/ProvasI-L2.tab", package = "microbiome"), 
    sep = ";"))
```


### Two-way matrix heatmap

Visualize the data matrix. For each bacteria, visualize deviation from the mean: values less than average are drawn in blue; values higher than average are in red:


```r
tmp <- microbiome::PlotMatrix(t(scale(t(dat2))), type = "twoway", mar = c(5, 
    12, 1, 1))
```

![plot of chunk heatmap-example](figure/heatmap-example.png) 


### Cross-correlating data sets

Cross-correlate the two data sets. The function returns correlations as well as uncorrected p-values and q-value estimates. Note that the q-value estimates are not strictly proper, as the comparisons are not independent. We use here the robust biweight midcorrelation measure (bicor) from the WGCNA package:


```r
# n.signif: remove rows and columns without at least n.signif significant
# association order: order rows and columns to highlight possible
# similarities
correlation.matrix <- microbiome::cross.correlate(t(dat1), t(dat2), method = "bicor", 
    mode = "matrix", order = TRUE, qth = 0.05)
```

```
## Error: 'x' and 'y' have incompatible dimensions (unequal numbers of rows).
```


Arrange the results in handy table format: 


```r
correlation.table <- microbiome::cmat2table(correlation.matrix)
```

```
## Error: object 'correlation.matrix' not found
```


### Correlation heatmaps

Rearrange the data and plot the heatmap and mark significant correlations with stars using shortcuts in the microbiome package. This reproduces Figure 3 of [this article](https://peerj.com/articles/32/), except that the row and column order might be different: 


```r
p <- correlation.heatmap(correlation.table, "X1", "X2", fill = "Correlation", 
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

The above examples provide handy shortcuts for heatmap visualization. If you need to tweak the code, modify directly the source code and ggplot2 routines:


```r

# Order the rows and columns according to levels argument:
correlation.table$X1 <- factor(correlation.table$X1, levels = as.character(correlation.table$X1))
```

```
## Error: object 'correlation.table' not found
```

```r
correlation.table$X2 <- factor(correlation.table$X2, levels = as.character(correlation.table$X2))
```

```
## Error: object 'correlation.table' not found
```

```r

# Plot the image
theme_set(theme_bw())
p <- ggplot(correlation.table, aes(x = X1, y = X2, fill = value))
```

```
## Error: object 'correlation.table' not found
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



