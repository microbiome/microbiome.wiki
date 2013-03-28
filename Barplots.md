### Coloured Barplots

The following example picks 20 random species from a species data vector and visualizes them as ordered barplot colored according to the L2 group. 


```r
library(microbiome)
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

```r
x <- read.profiling(level = "species", data.dir = system.file("extdata", package = "microbiome"), 
    log10 = TRUE)[, 1]
x <- sample(x, 20)
p <- phylo.barplot(x, color.level = "L2", title = "My title")
```

![plot of chunk barplot-example](figure/barplot-example.png) 




### A longer version with source code

The following example picks 20 random species and visualizes the HITChip signal as ordered barplot. In this example the bars are colored according to the L2 group. 


```r
# Load the package
library(microbiome)

# Load simulated oligo-level data:
data.directory <- system.file("extdata", package = "microbiome")
species.matrix.log.simulated <- read.profiling(level = "species", data.dir = data.directory, 
    log10 = TRUE)
phylogeny.info <- read.profiling(level = "phylogeny.full", data.dir = data.directory)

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

# Define colors for L1/L2 groups
l2.colors <- rainbow(length(unique(df$L2)))
names(l2.colors) <- as.character(unique(df$L2))

l1.colors <- rainbow(length(unique(df$L1)))
names(l1.colors) <- as.character(unique(df$L1))

# Rearrange the data.frame
m <- melt(df)

# Sort by signal (ie. change order of factors for plot)
df <- within(df, species <- factor(species, levels = species[order(abs(signal))]))

# Plot the image
p <- ggplot(aes(x = species, y = signal, fill = L2), data = df)
p <- p + scale_fill_manual(values = l2.colors[as.character(levels(df$L2))])

p <- p + geom_bar(position = "identity", stat = "identity") + theme_bw() + coord_flip()
p <- p + ylab("Fold change") + xlab("") + ggtitle("My barplot")
p <- p + theme(legend.position = "right")
p <- p + theme(panel.border = element_rect())

print(p)
```

![plot of chunk barplot-example2](figure/barplot-example2.png) 

