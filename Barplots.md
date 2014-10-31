### Coloured Barplots

The following example picks 20 random species from a species data vector and visualizes them as ordered barplot colored according to the L2 group. Here with simulated example data. See [read.profiling](reading) to use your own data files.


```r
library(microbiome, quietly = TRUE)

# Microbiota profiling data. Read as: bacteria x samples matrix
data(peerj32)  # From https://peerj.com/articles/32/
l2.log10.simulated <- t(peerj32$microbes)

# Pick example data and visualize
x <- l2.log10.simulated[,1]
phylogeny.info <- GetPhylogeny("HITChip")
p <- phylo.barplot(x, color.level = "L1", title = "My title", phylogeny.info = phylogeny.info)
```

```
## Error: object 'x.level' not found
```


### A longer version with source code

The following example picks 20 random species and visualizes the HITChip signal as ordered barplot. In this example the bars are colored according to the L2 group. 


```r
# Load Phylogeny
phylogeny.info <- GetPhylogeny("HITChip")

# Get example data 
data.directory <- system.file("extdata", package = "microbiome")
species.log10.simulated <- read.profiling(level = "species", method = "frpa", data.dir = data.directory, log10 = TRUE)  

# Pick 20 species from first sample at random
taxa <- rownames(species.log10.simulated)[sample(nrow(species.log10.simulated), 20)]

# Signal of the selected taxa at first sample
signal <- species.log10.simulated[taxa,1]

# Higher-level taxonomic groups for the taxa
l2 <- droplevels(levelmap(taxa, level.from = "taxa", level.to = "L2", phylogeny.info = phylogeny.info)$L2)
```

```
## Error: object 'sl' not found
```

```r
l1 <- droplevels(levelmap(taxa, level.from = "taxa", level.to = "L1", phylogeny.info = phylogeny.info)$L1)
```

```
## Error: object 'sl' not found
```

```r
# Collect all into a data.frame
df <- list()
df$taxa <- taxa
df$L2 <- l2
df$L1 <- l1
```

```
## Error: object 'l1' not found
```

```r
df$signal <- signal
df <- data.frame(df)
```

```
## Error: arguments imply differing number of rows: 20, 44
```

```r
# Define colors for L1/L2 groups
l2.colors <- rainbow(length(unique(df$L2)))
names(l2.colors) <- as.character(unique(df$L2))

l1.colors <- rainbow(length(unique(df$L1)))
names(l1.colors) <- as.character(unique(df$L1))

# Rearrange the data.frame
m <- melt(df)

# Sort by signal (ie. change order of factors for plot)
df <- within(df, taxa <- factor(taxa, levels = taxa[order(abs(signal))]))

# Plot the image
p <- ggplot(aes(x = taxa, y = signal, fill = L2), data = df) 
<<<<<<< HEAD
```

```
## Error: ggplot2 doesn't know how to deal with data of class list
```

```r
=======
>>>>>>> 19a59384b85504870f957ca3ff3e9be41803e8fc
p <- p + scale_fill_manual(values = l2.colors[as.character(levels(df$L2))])
```

```
## Error: non-numeric argument to binary operator
```

<<<<<<< HEAD
```r
p <- p + geom_bar(position="identity", stat = "identity") + theme_bw() + coord_flip()
```

```
## Error: non-numeric argument to binary operator
```

```r
p <- p + ylab("Fold change") + xlab("") + ggtitle("My barplot")
```

```
## Error: non-numeric argument to binary operator
```

```r
=======
p <- p + geom_bar(position="identity", stat = "identity") + theme_bw() + coord_flip()
p <- p + ylab("Fold change") + xlab("") + ggtitle("My barplot")
>>>>>>> 19a59384b85504870f957ca3ff3e9be41803e8fc
p <- p + theme(legend.position="right")
p <- p + theme(panel.border=element_rect())

print(p)
```

```
## NULL
```
