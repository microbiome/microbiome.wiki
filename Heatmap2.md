Below, we show some examples on how to construct heatmap visualizations in R. 

As an example, let us visualize the correlations between intestinal bacteria and blood serum lipids, using the data from Lahti et al. (2013) Associations between the human intestinal microbiota, Lactobacillus rhamnosus GG and serum lipids indicated by integrated analysis of high-throughput profiling data [PeerJ 1:e32 http://dx.doi.org/10.7717/peerj.32](https://peerj.com/articles/32/). In particular, let us reproduce the Heatmap in Figure 3 plus other heatmap visualization examples.



```r

# Download and extract the tarball (data stored in Data/ directory):: wget
# https://dfzljdn9uc3pi.cloudfront.net/2013/32/1/SupplementalDataS2.tar.gz
# tar -zxvf
# https://dfzljdn9uc3pi.cloudfront.net/2013/32/1/SupplementalDataS2.tar.gz

# Read HITChip genus-level intestinal microbiota-profiling data
hit <- read.csv("Data/SupplementalDataHITChipS3.tab", sep = " ", skip = 1, header = FALSE, 
    row.names = 1)

# Logarithmize the data
hit <- log10(hit)

# The taxon names are unfortunately space-separated, so they need to be
# specified and read in manually from the file:
h <- unlist(strsplit(readLines("Data/SupplementalDataHITChipS3.tab", n = 1), 
    " "))
inds <- list(1, 2, 3, 4, 5:8, 9:11, 12, 13, 14:17, 18:21, 22:25, 26, 27, 28:30, 
    31, 32, 33:36, 37:40, 41:44, 45:48, 49:52, 53:56, 57:60, 61:64, 65, 66:68, 
    69, 70:73, 74:77, 78, 79:82, 83, 84:87, 88, 89:92, 93:96, 97:100, 101:104, 
    105:108, 109:112, 113:116, 117:120, 121:124, 125:128, 129:132, 133:136, 
    137, 138:141, 142:145, 146, 147:149, 150, 151:154, 155:158, 159:162, 163, 
    164:167, 168:171, 172:175, 176:179, 180:183, 184:187, 188:191, 192:195, 
    196:199, 200, 201, 202, 203, 204, 205:208, 209:212, 213:216, 217:220, 221:224, 
    225:228, 229:232, 233, 234, 235:238, 239:242, 243, 244, 245:248, 249, 250, 
    251, 252:255, 256:259, 260:263, 264:267, 268:271, 272:275, 276:279, 280:283, 
    284:287, 288:291, 292:295, 296:299, 300:303, 304, 305:307, 308, 309:312, 
    313:316, 317:320, 321:324, 325:328, 329:332, 333, 334:337, 338, 339:342, 
    343:346, 347:350, 351:354, 355:358, 359:361, 362:363, 364:365, 366:368, 
    369:371, 372:373, 374:375, 376, 377:379, 380, 381:383, 384, 385:387)
nams <- sapply(inds, function(i) {
    paste(h[i], collapse = " ")
})

# Add the retrieved taxon names to HITChip data columns
colnames(hit) <- nams


# Read Lipidomic profiling data
lip <- read.csv("Data/SupplementalDataLipidsS2.tab", sep = " ", row.names = 1)
lip2 <- apply(lip, 2, function(x) as.numeric(gsub("\\,", "\\.", x)))
dimnames(lip2) <- dimnames(lip)
# Logarithmize the data
lip <- log10(lip2)
```

    


```r
library(microbiome)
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

# Visualize the data matrix: values less than average are blue; values
# higher than average are red;
dat1 <- lip
dat2 <- hit
tmp <- PlotMatrix(t(scale(dat2)), type = "twoway", mar = c(5, 10, 1, 1))
```

![plot of chunk heatmap-example](figure/heatmap-example.png) 


Denote significant correlations with stars. First, cross-correlate two data sets:


```r
# Cross-correlate the two data sets n.signif: remove rows and columns
# without at least 1 significant association order in visually appealing
# order
correlation.matrix <- cross.correlate(dat1, dat2, method = "pearson", n.signif = 1, 
    mode = "matrix", order = TRUE, qth = 0.05)
```

![plot of chunk heatmap-crosscorrelate](figure/heatmap-crosscorrelate.png) 


Rearrange the data and plot the heatmap and mark significant correlations with stars using shortcuts in the microbiome package:


```r
correlation.table <- cross.correlate(dat1, dat2, method = "pearson", mode = "table", 
    qth = TRUE)

p <- correlation.heatmap(correlation.table, "X1", "X2", fill = "pearson", star = "qvalue", 
    qvalue.threshold = 0.05)
```

![plot of chunk heatmap-example-stars2](figure/heatmap-example-stars2.png) 

```r

print(p)
```


Or by modifying the source code:


```r
# Arrange correlation matrix into a table format
df <- melt(correlation.matrix$cor)

# Add pre-calculated q-values
df$qvalue <- melt(correlation.matrix$qval)$value

# Order the entities for appealing visualization
df$Var1 <- factor(df$Var1, levels = rownames(correlation.matrix$cor))
```

```
## Error: replacement has 0 rows, data has 2136
```

```r
df$Var2 <- factor(df$Var2, levels = rev(colnames(correlation.matrix$cor)))
```

```
## Error: replacement has 0 rows, data has 2136
```

```r

# Plot the image
theme_set(theme_bw())
p <- ggplot(df, aes(x = Var1, y = Var2, fill = value))
p <- p + geom_tile()
p <- p + scale_fill_gradientn("Correlation", breaks = seq(from = -1, to = 1, 
    by = 0.2), colours = c("darkblue", "blue", "white", "red", "darkred"), limits = c(-1, 
    1))
p <- p + xlab("") + ylab("")

# Mark significant cells with stars
p <- p + opts(axis.text.x = theme_text(angle = 90))
p <- p + geom_text(data = subset(df, qvalue < 0.05), aes(x = Var1, y = Var2, 
    label = "+"), col = "white", size = 5)

print(p)
```

```
## Error: object 'Var1' not found
```



