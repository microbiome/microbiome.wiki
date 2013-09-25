The [microbiome package](https://github.com/microbiome/microbiome) contains handy tools for heatmap visualization and cross-correlating data sets. Tested in Ubuntu with R-2.15.2. Source code can be found at [microbiome Github repo](https://github.com/microbiome/microbiome/tree/master/R). If you use these tools in publications, kindly cite [microbiome.github.com](http://microbiome.github.com)




### Load R libraries

Load (and install if needed) the necessary R libraries:


```r
# Microbiome package, see: https://github.com/microbiome/microbiome To
# install the package, use: library(devtools, quietly = TRUE);
# install_github('microbiome', 'microbiome', ref = 'master')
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
## *  Package WGCNA 1.27.1 loaded.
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




### PCA visualization with densities

Visualize deviation of all bacteria from their population mean (smaller: blue; higher: red):


```r
# Project data on 2D display with PCA (visualize subjects based on 20
# random features)
set.seed(423542)
proj <- microbiome::project.data(dat1[, sample(ncol(dat1), 10)], type = "PCA")

# Produce the plot
p <- density.plot(proj)

# Visualize
print(p)
```

![plot of chunk density](figure/density.png) 


### Same with ggplot2

The above example gives a shortcut for the following:


```r

# Arrange projected data onto a data frame
coms <- intersect(rownames(proj), rownames(meta))
df <- as.data.frame(cbind(proj[coms, ], meta[coms, ]))
names(df) <- c("x", "y", colnames(meta))
df$time <- factor(df$time)

# Determine bandwidth for density estimation
library(MASS)
bw <- c(bandwidth.nrd(df[["x"]]), bandwidth.nrd(df[["y"]]))

# Construct the figure with ggplot2
library(ggplot2)
theme_set(theme_bw(15))
p <- ggplot(df)

# Add densities
p <- p + stat_density2d(aes(x = x, y = y, fill = ..density..), geom = "raster", 
    stat_params = list(h = bw, contour = F), geom_params = list())
p <- p + scale_fill_gradient(low = "white", high = "black")

# Add points
p <- p + geom_point(aes(x = x, y = y, color = subject), size = 1.5)

# Add labels
p <- p + xlab("PCA 1") + ylab("PCA 2") + ggtitle("Density plot")
p <- p + scale_colour_discrete(name = "Subject")

# Plot the figure
print(p)
```

![plot of chunk density2](figure/density2.png) 



