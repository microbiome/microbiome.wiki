
The [microbiome package](https://github.com/microbiome/microbiome) contains handy tools for heatmap visualization and cross-correlating data sets. Tested in Ubuntu with R-2.15.2.


### Load R libraries

Load (and install if needed) the necessary R libraries:


```r
# Install and load the necessary libraries if (try(library(devtools)) ==
# 'try-error') {install.packages('devtools')}
library(devtools, quietly = TRUE, verbose = FALSE)

# Microbiome package, see: https://github.com/microbiome/microbiome
# install_github('microbiome', 'microbiome', ref = 'master')
library(microbiome, quietly = TRUE, verbose = FALSE)
```


### Get example data

Let us use example data from [Lahti et al. PeerJ 1:e32, 2013](https://peerj.com/articles/32/) to visualize correlations between intestinal bacteria and host metabolism.


```r
dat1 <- log10(read.csv(system.file("extdata/ProvasI-Lipid.tab", package = "microbiome"), 
    sep = ";"))
dat2 <- log10(read.csv(system.file("extdata/ProvasI-L2.tab", package = "microbiome"), 
    sep = ";"))
```


### Two-way matrix heatmap

For 20 randomly selected bacteria, visualize deviation from the mean: values less than average are drawn in blue; values higher than average are in red. 


```r
scaled.data <- t(scale(dat2))
scaled.data <- scaled.data[sample(rownames(scaled.data), 20), ]
tmp <- microbiome::PlotMatrix(scaled.data, type = "twoway", mar = c(5, 12, 1, 
    1))
```

![plot of chunk heatmapexample](figure/heatmapexample.png) 


### Cross-correlating data sets

Cross-correlate the two data sets. The function returns correlations as well as uncorrected p-values and q-value estimates. Note that the q-value estimates are not strictly proper, as the comparisons are not independent. In this examples, let's use robust biweight midcorrelation ('bicor'):


```r
correlations <- microbiome::cross.correlate(dat1, dat2, method = "bicor", mode = "matrix", 
    order = TRUE)
```


Arrange the results in handy table format: 


```
## The following object(s) are masked _by_ '.GlobalEnv':
## 
##     correlation
## The following object(s) are masked from 'x (position 3)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 4)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 5)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 6)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 7)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 8)':
## 
##     correlation, qvalue, X1, X2
## The following object(s) are masked from 'x (position 9)':
## 
##     correlation, qvalue, X1, X2
```


```r
correlation.table <- microbiome::cmat2table(correlations)
```


### Correlation heatmaps

Rearrange the data and plot the heatmap and mark significant correlations with stars to reproduce Figure 3 of [this article](https://peerj.com/articles/32/): 


```r
p <- microbiome::correlation.heatmap(correlation.table, "X1", "X2", fill = "Correlation", 
    star = "qvalue", qvalue.threshold = 0.05)
```


```r
print(p)
```

![plot of chunk heatmap-example-stars3](figure/heatmap-example-stars3.png) 



### Heatmaps with ggplot2

The above examples provide handy shortcuts for heatmap visualization. If you need to tweak the code, modify directly the function source code, or use the following ggplot2 routines:


```r
# Order the rows and columns according to levels argument:
correlation.table$X1 <- factor(correlation.table$X1, levels = unique(as.character(correlation.table$X1)))
correlation.table$X2 <- factor(correlation.table$X2, levels = unique(as.character(correlation.table$X2)))

# Plot the image
theme_set(theme_bw())
subtable <- subset(correlation.table, qvalue < 0.05)
p <- ggplot(subtable, aes(x = X1, y = X2, fill = Correlation))
p <- p + geom_tile()
p <- p + scale_fill_gradientn("Correlation", breaks = seq(from = -1, to = 1, 
    by = 0.2), colours = c("darkblue", "blue", "white", "red", "darkred"), limits = c(-1, 
    1))
p <- p + xlab("") + ylab("")

# Mark significant cells with stars
p <- p + opts(axis.text.x = theme_text(angle = 90))
p <- p + geom_text(data = subset(correlation.table, qvalue < 0.05), aes(x = X1, 
    y = X2, label = "+"), col = "white", size = 5)
```



```r
print(p)
```

![plot of chunk heatmap-example-starsB](figure/heatmap-example-starsB.png) 



