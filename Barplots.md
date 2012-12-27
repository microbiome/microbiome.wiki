## Barplot examples




```r
# Load the package
library(microbiome)
```

```
##      Package    LibPath                                        Item      
## [1,] "affydata" "/home/lei/R/x86_64-pc-linux-gnu-library/2.15" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
```

```r

# Load simulated oligo-level data:
data.directory <- system.file("extdata", package = "microbiome")
species.matrix.log.simulated <- read.profiling(level = "species", data.dir = data.directory, 
    log10 = TRUE)
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)

# Pick 20 species from first sample at random
species <- rownames(species.matrix.log.simulated)[sample(1033, 20)]

# Signal of the selected species at first sample
signal <- species.matrix.log.simulated[species, 1]

# Higher-level taxonomic groups for the species
l2 <- droplevels(levelmap(species, level.from = "species", level.to = "L2", 
    phylogeny.info = phylogeny.info)$L2)
l1 <- droplevels(levelmap(species, level.from = "species", level.to = "L1", 
    phylogeny.info = phylogeny.info)$L1)

# Collect all into a data.frame
df <- list()
df$species <- species
df$L2 <- l2
df$L1 <- l1
df$signal <- signal
df <- data.frame(df)

# Rearrange the data.frame
m <- melt(df)

# Sort by signal (ie. change order of factors for plot)
df <- within(df, species <- factor(species, levels = species[order(signal)]))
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
print(p)
```

![plot of chunk barplot-example](figure/barplot-example.png) 

