## Barplot examples




```r
# Load the package
library(microbiome)

# Load simulated oligo-level data:
data.directory <- system.file("extdata", package = "microbiome")
species.matrix.log.simulated <- read.profiling(level = "species", data.dir = data.directory, 
    log10 = TRUE)
```

```
## Logarithmizing the data
```

```r
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)

# Pick 20 species from first sample at random
species <- droplevels(rownames(species.matrix.log.simulated)[sample(1033, 20)])
```

```
## Error: no applicable method for 'droplevels' applied to an object of class
## "character"
```

```r

# Signal of the selected species at first sample
signal <- species.matrix.log.simulated[species, 1]
```

```
## Error: object 'species' not found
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

m <- melt(df)
```

```
## Using as id variables
```

```r

# Sort by signal (ie. change order of factors for plot)
df <- within(df, species <- factor(species, levels = species[order(signal)]))
```

```
## Error: object 'species' not found
```

```r
l2.colors <- rainbow(length(unique(df$L2)))
names(l2.colors) <- colnames(as.character(unique(df$L2)))
# p <- ggplot2::qplot(species, signal, fill = L2, data = df, geom='bar',
# position='identity')
p <- ggplot(aes(x = species, y = signal, fill = L2), data = df)
p <- p + geom_bar(position = "identity", stat = "identity")
p <- p + theme_bw() + coord_flip()
p <- p + ylab("Fold change") + xlab("") + ggtitle("My barplot")
p <- p + theme(legend.position = "right")
p <- p + scale_fill_manual(values = l2.colors[as.character(levels(df$L2))])
p <- p + theme(panel.border = element_rect())
```

