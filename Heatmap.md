
The [microbiome package](https://github.com/microbiome/microbiome) contains handy tools for heatmap visualization and cross-correlating data sets. Tested in Ubuntu with R-2.15.2. Source code can be found at [microbiome Github repo](https://github.com/microbiome/microbiome/tree/master/R). If you use these tools in publications, kindly cite [this article](https://peerj.com/articles/32/). 


### Load R libraries

Load (and install if needed) the necessary R libraries:


```r
# Microbiome package, see: https://github.com/microbiome/microbiome To
# install the package, use: library(devtools, quietly = TRUE);
# install_github('microbiome', 'microbiome', ref = 'master')
library(microbiome, quietly = TRUE)
```


### Get example data

Let us visualize correlations between intestinal bacteria and host
metabolism based on data from [Lahti et al. PeerJ 1:e32,
2013](https://peerj.com/articles/32/):


```r
data(peerj32)  # From https://peerj.com/articles/32/
dat1 <- peerj32$lipids  # Lipids (44 samples x 389 lipids)
dat2 <- peerj32$microbes  # Microbiota (44 samples x 130 bacteria)
meta <- peerj32$meta
```





### Interactive correlation heatmap

For interactive correlation heatmap, see <a href="http://roihu.info/temp/D3/">this example</a>.

### Two-way matrix heatmap

Visualize deviation of all bacteria from their population mean (smaller: blue; higher: red):


```r
dat <- t(scale(dat2))  # Shift mean to zero for each bacteria
hm <- heatmap(dat)  # Find visually appealing order for rows and columns
tmp <- microbiome::PlotMatrix(dat[hm$rowInd, hm$colInd], type = "twoway", mar = c(5, 
    12, 1, 1), cex.axis = 0.5)
```

![plot of chunk heatmapexample](figure/heatmapexample.png) 


### Cross-correlating data sets

Cross-correlate columns of two data sets. This will return correlations, raw p-values, and q-value estimates (not strictly proper as the comparisons are not independent). Here we use robust biweight midcorrelation ('bicor') from the [WGCNA package](http://labs.genetics.ucla.edu/horvath/CoexpressionNetwork/Rpackages/WGCNA/). Keep only those elements that have at least only one significant correlation (n.signif):


```r
correlations <- microbiome::cross.correlate(dat1, dat2, method = "bicor", mode = "matrix", 
    n.signif = 1, p.adj.threshold = 0.05, p.adj.method = "qvalue")
```

```
## ==========================================================================
## *
## *  Package WGCNA 1.34 loaded.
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


Arrange the results in handy table format: 


```r
correlation.table <- microbiome::cmat2table(correlations)
head(correlation.table)
```

```
##              X1                               X2 Correlation    p.adj
## 1219 TG.54.5..1      Ruminococcus gnavus et rel.      0.7208 0.001501
## 1205   TG.52.5.      Ruminococcus gnavus et rel.      0.6996 0.002757
## 1198   TG.50.4.      Ruminococcus gnavus et rel.      0.6852 0.003282
## 751   PC.40.7e.                     Helicobacter     -0.6838 0.003282
## 565   PC.40.7e. Eubacterium cylindroides et rel.     -0.6771 0.003282
## 1218 TG.54.4..1      Ruminococcus gnavus et rel.      0.6768 0.003282
```


### Correlation heatmaps

Rearrange the data and plot the heatmap and mark significant correlations with stars to reproduce microbiota-lipidome heatmap from [this article](https://peerj.com/articles/32/): 


```r
p <- microbiome::correlation.heatmap(correlation.table, "X1", "X2", fill = "Correlation", 
    star = "p.adj", p.adj.threshold = 0.05)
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
```

```
## Error: could not find function "theme_set"
```

```r

# Pick only the correlations with q<0.05 Note: this will leave other cells
# empty
subtable <- subset(correlation.table, p.adj < 0.05)

# Arrange the figure
p <- ggplot(subtable, aes(x = X1, y = X2, fill = Correlation))
```

```
## Error: could not find function "ggplot"
```

```r
p <- p + geom_tile()
```

```
## Error: could not find function "geom_tile"
```

```r
p <- p + scale_fill_gradientn("Correlation", breaks = seq(from = -1, to = 1, 
    by = 0.2), colours = c("darkblue", "blue", "white", "red", "darkred"), limits = c(-1, 
    1))
```

```
## Error: could not find function "scale_fill_gradientn"
```

```r
p <- p + opts(axis.text.x = theme_text(angle = 90)) + xlab("") + ylab("")
```

```
## Error: could not find function "opts"
```

```r

# Mark the most significant cells with stars
p <- p + geom_text(data = subset(correlation.table, p.adj < 0.02), aes(x = X1, 
    y = X2, label = "+"), col = "white", size = 5)
```

```
## Error: could not find function "geom_text"
```



```r
print(p)
```

![plot of chunk heatmap-example-starsB](figure/heatmap-example-starsB.png) 


### Heatmap with text

For detailed information, might be handy to print the actual values on
top of the heatmap:


```r
correlations <- microbiome::cross.correlate(dat1, dat2, method = "bicor", mode = "table", 
    n.signif = 1, p.adj.threshold = 0.01, p.adj.method = "qvalue")

theme_set(theme_bw(20))
```

```
## Error: could not find function "theme_set"
```

```r
df <- correlations
df$X1 <- factor(df$X1)
df$X2 <- factor(df$X2)
p <- ggplot(df, aes(X1, X2, group = X2))
```

```
## Error: could not find function "ggplot"
```

```r
p <- p + geom_tile(aes(fill = Correlation))
```

```
## Error: could not find function "geom_tile"
```

```r
p <- p + geom_text(aes(fill = df$Correlation, label = round(df$Correlation, 
    1)))
```

```
## Error: could not find function "geom_text"
```

```r
# p <- p + scale_fill_gradient(low = 'white', high = 'red')
p <- p + scale_fill_gradientn("Correlation", breaks = seq(from = -1, to = 1, 
    by = 0.1), colours = c("blue", "white", "red"), limits = c(-1, 1))
```

```
## Error: could not find function "scale_fill_gradientn"
```

```r
p <- p + theme(axis.text.x = element_text(angle = 60, vjust = 0.5)) + xlab("") + 
    ylab("")
```

```
## Error: could not find function "theme"
```

```r
print(p)
```

![plot of chunk heatmap-example-text](figure/heatmap-example-text.png) 



### Oligo heatmap

This reproduces the oligo-level heatmap from profiling script. If there are problems, try to tune ppcm, figureratio and fontsize (see help(add.heatmap) for details)


```r
library(HITChipDB)
```

```
##      Package    LibPath                                            
## [1,] "affydata" "/home/antagomir/R/x86_64-pc-linux-gnu-library/3.0"
##      Item       Title                        
## [1,] "Dilution" "AffyBatch instance Dilution"
```

```r

# Load Phylogeny
phylogeny.info <- GetPhylogeny("HITChip")

# Load oligo-level data

# Replace data.directory here with your own profiling script output data
# directory
data.directory <- system.file("extdata", package = "microbiome")

oligodata <- read.profiling(level = "oligo", log10 = FALSE, data.dir = data.directory)

# Produce the plot and save it to the working directory
hc.params <- add.heatmap(log10(oligodata), output.dir = ".", phylogeny.info = phylogeny.info)
```

