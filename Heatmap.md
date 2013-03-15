## Visualization routines

Examples below with simulated data. See [read.profiling](reading) to use your 
own data:

### General-purpose matrix heatmap


```r
library(microbiome)

# Define data directory (here example data)
data.directory <- system.file("extdata", package = "microbiome")

# Load example data
L1.log10.simulated <- read.profiling(level = "L1", method = "frpa", data.dir = data.directory, 
    log10 = TRUE)
```

```
## Warning: cannot open file
## '/home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/L1-frpa.tab':
## No such file or directory
```

```
## Error: cannot open the connection
```

```r

# Manipulate the data matrix: compare each phylotype to its own mean
# across samples. This will shift the mean of each phylotype to 0
dc <- t(centerData(t(L1.log10.simulated)))
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 't': Error in t(L1.log10.simulated) : error in evaluating the
## argument 'x' in selecting a method for function 't': Error: object
## 'L1.log10.simulated' not found
```

```r

# Visualize the data matrix: values less than average are blue; values
# higher than average are red;
tmp <- PlotMatrix(dc, type = "twoway", mar = c(5, 10, 1, 1))
```

```
## Error: object 'dc' not found
```


Denote significant correlations with stars. First, cross-correlate two data sets:


```r
# Here, cross-correlate the data with itself.  Also possible to
# cross-correlate two different data sets.  that are from the same
# samples.
dat1 <- dc
```

```
## Error: object 'dc' not found
```

```r
dat2 <- dc
```

```
## Error: object 'dc' not found
```

```r

# Cross-correlate the two data sets n.signif: remove rows and columns
# without at least 1 significant association order in visually appealing
# order
cors <- cross.correlate(dat1, dat2, method = "spearman", n.signif = 1, mode = "matrix", 
    order = TRUE, qth = 0.05)
```

```
## Error: object 'dat1' not found
```


Rearrange the data and plot the heatmap and mark significant correlations with stars using shortcuts in the microbiome package:


```r

cors <- cross.correlate(dat1, dat2, method = "spearman", mode = "table", qth = TRUE)
```

```
## Error: object 'dat1' not found
```

```r

p <- correlation.heatmap(cors, "X1", "X2", fill = "spearman", star = "qvalue", 
    qvalue.threshold = 0.05)
```

```
## Error: object 'cors' not found
```

```r

print(p)
```

![plot of chunk heatmap-example-stars2](figure/heatmap-example-stars2.png) 


Or by modifying the source code:


```r
# Arrange correlation matrix into a table format
df <- melt(cors$cor)
```

```
## Error: object 'cors' not found
```

```r

# Add pre-calculated q-values
df$qvalue <- melt(cors$qval)$value
```

```
## Error: object 'cors' not found
```

```r

# Order the entities for appealing visualization
df$Var1 <- factor(df$Var1, levels = rownames(cors$cor))
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'rownames': Error: object 'cors' not found
```

```r
df$Var2 <- factor(df$Var2, levels = rev(colnames(cors$cor)))
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'colnames': Error: object 'cors' not found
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
```

```
## Error: comparison (3) is possible only for atomic and list types
```

```r

print(p)
```

```
## Error: object 'Var1' not found
```




### Oligoprofile heatmap

Reproduce and modify the oligo heatmap of the [run.profiling.script](profiling). Plots heatmap of the oligo profiles together with phylotype groups and sample clusters. Reload and plot preprocessed data from the [run.profiling.script](profiling) by using the [read.profiling](reading) function, assuming you have stored the output in directory "datadirectory/". Start by reading the data:


```r
# Define data directory (here: simulated data directory)
data.directory <- system.file("extdata", package = "microbiome")

# Read Oligo level data in original domain
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/oligoprofile.tab
```

```r

# Read Oligo-phylogeny mapping table
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)
```

```
## Reading
## /home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/phylogeny.tab
```


Save the image in a file (too large to be opened directly in
R). To prevent ordering of the rows, use hclust.method = NULL in the
function call:


```r
library(microbiome)
ppcm <- 150
png(filename = "oligoprofileClustering.png", width = max(trunc(ppcm * 21), trunc(ppcm * 
    21 * ncol(oligo.matrix.nolog.simulated)/70)), height = trunc(ppcm * 29.7))
phylogeny.info <- GetPhylogeny("HITChip")
# Or get the data from your data directory phylogeny.info <-
# read.profiling(level = 'phylogeny.info', data.dir = data.directory)
tmp <- PlotPhylochipHeatmap(oligo.matrix.nolog.simulated, phylogeny.info, level = "L1")
dev.off()
```


