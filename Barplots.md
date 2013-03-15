### Coloured Barplots

The following example picks 20 random species and visualizes the HITChip signal as ordered barplot. In this example the bars are colored according to the L2 group. 



```r
# Load the package
library(microbiome)

# Load simulated oligo-level data:
data.directory <- system.file("extdata", package = "microbiome")
species.matrix.log.simulated <- read.profiling(level = "species", data.dir = data.directory, 
    log10 = TRUE)
```

```
## Error: cannot open the connection
```

```r
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)

# Pick 20 species from first sample at random
species <- rownames(species.matrix.log.simulated)[sample(1033, 20)]
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'rownames': Error: object 'species.matrix.log.simulated' not
## found
```

```r

# Signal of the selected species at first sample
signal <- species.matrix.log.simulated[species, 1]
```

```
## Error: object 'species.matrix.log.simulated' not found
```

```r

# Higher-level taxonomic groups for the species
l2 <- droplevels(levelmap(species, level.from = "species", level.to = "L2", 
    phylogeny.info = phylogeny.info)$L2)
```

```
## Error: object 'species' not found
```

```r
l1 <- droplevels(levelmap(species, level.from = "species", level.to = "L1", 
    phylogeny.info = phylogeny.info)$L1)
```

```
## Error: object 'species' not found
```

```r

# Collect all into a data.frame
df <- list()
df$species <- species
```

```
## Error: object 'species' not found
```

```r
df$L2 <- l2
```

```
## Error: object 'l2' not found
```

```r
df$L1 <- l1
```

```
## Error: object 'l1' not found
```

```r
df$signal <- signal
```

```
## Error: object 'signal' not found
```

```r
df <- data.frame(df)

# Define colors for L1/L2 groups
l2.colors <- rainbow(length(unique(df$L2)))
names(l2.colors) <- as.character(unique(df$L2))

l1.colors <- rainbow(length(unique(df$L1)))
names(l1.colors) <- as.character(unique(df$L1))

# Rearrange the data.frame
m <- melt(df)

# Sort by signal (ie. change order of factors for plot)
df <- within(df, species <- factor(species, levels = species[order(abs(signal))]))
```

```
## Error: object 'species' not found
```

```r

# Plot the image
p <- ggplot(aes(x = species, y = signal, fill = L2), data = df)
p <- p + scale_fill_manual(values = l2.colors[as.character(levels(df$L2))])

p <- p + geom_bar(position = "identity", stat = "identity") + theme_bw() + coord_flip()
p <- p + ylab("Fold change") + xlab("") + ggtitle("My barplot")
p <- p + theme(legend.position = "right")
p <- p + theme(panel.border = element_rect())

print(p)
```

```
## Error: object 'species' not found
```

