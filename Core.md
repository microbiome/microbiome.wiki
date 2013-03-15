Examples on determining the common core microbiota for the given profiling data set, as in Salonen A, et al. (2012) [The adult intestinal core microbiota is determined by analysis depth and health status](http://onlinelibrary.wiley.com/doi/10.1111/j.1469-0691.2012.03855.x/abstract), Clinical Microbiology and Infection 18:16–20. Examples with simulated data. See [read.profiling](reading) to use your own data files:

### Determine the core ('blanket analysis')


```r
library(microbiome)
data.directory <- system.file("extdata", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Error: cannot open the connection
```

```r
core <- createCore(genus.matrix.log10.simulated, I.thr = 1.8)
```

```
## Error: object 'genus.matrix.log10.simulated' not found
```


### Visualize the core


```r
# Core 3D visualization
tmp <- Core3D(core)
```

```
## Error: object 'core' not found
```

```r

# Core 2D visualization
tmp <- Core2D(core, colnum = 3)
```

```
## Error: object 'core' not found
```








<!--
### Bootstrap, cumulative plot and core frequencies 

<pre><code>bs <- bootstrap.microbes(dat, Nsample = ncol(dat), minPrev = 2, I.thr = low.thresh, Nboot = nb, ncore = 1)
fnam <- plot_cumulative(bs, writedir, nam, ylim = c(-1,1), phylogeny.info = phylogeny.info)
write.table(bs, file = "CoreFrequencies", sep = "\t", row.names = F, quote = F)
</pre></code>

### Rarefaction curve

<pre><code>rf.count <- sapply(1:ncol(dat), function (i) {bootstrap.microbecount(dat, minprev = 1, Nsample = i, I.thr = low.thresh, Nboot = nb, ncore = 1)})
plot(1:ncol(dat), rf.count[2,], type = "l", ylim = range(rf.count), xlab = "Sample size", ylab = "No. species detected")
lines(as.numeric(rf.count[1,]), lty = "dashed")
lines(as.numeric(rf.count[3,]), lty = "dashed")
</pre></code>

### Rarefaction core

<pre><code>rf.core <- sapply(1:ncol(dat), function (i) {bootstrap.microbecount(dat, minprev = i, Nsample = i, I.thr = low.thresh, Nboot = nb, ncore = 1)})
plot(1:ncol(dat), rf.core[2,], type = "l", ylim = range(rf.core), xlab = "Sample size", ylab = "No. species present in all")
lines(rf.core[1,], lty = "dashed")
lines(rf.core[3,], lty = "dashed")
</pre></code>
-->
