# NetResponse examples

Examples on running NetResponse algorithm and visualizing the
results. The algorithm combines network and functional information to
detect coherent subnetworks that reveal distinct activation modes
across conditions. Kindly cite [this
article](http://bioinformatics.oxfordjournals.org/content/26/21/2713.short).


```r
library(netresponse)

# Generate simulated data
res <- generate.toydata()
D <- res$data
component.means <- res$means
component.sds <- res$sds
sample2comp <- res$sample2comp

# Fit NetResponse model
set.seed(4243)
res <- detect.responses(D, mixture.method = "vdp", pca.basis = TRUE)
```

```
## Error: datamatrix needs to be in one of the following formats: matrix;
## Matrix; data.frame
```

```r

# List subnets (each is a list of nodes)
subnet.id <- names(get.subnets(res))[[1]]
```

```
## Error: unable to find an inherited method for function 'get.subnets' for
## signature '"list"'
```


### PCA visualization


```r
vis <- plot.responses(res, subnet.id, plot.mode = "pca")
```

```
## Error: object 'subnet.id' not found
```


### Network visualization


```r
vis <- plot.responses(res, subnet.id, plot.mode = "network")
```

```
## Error: object 'subnet.id' not found
```


### Heatmap visualization


```r
vis <- plot.responses(res, subnet.id, plot.mode = "heatmap")
```

```
## Error: object 'subnet.id' not found
```


### Boxplot visualization


```r
vis <- plot.responses(res, subnet.id, plot.mode = "boxplot.data")
```

```
## Error: object 'subnet.id' not found
```


### Barplot visualization


```r
vis <- plot.responses(res, subnet.id, plot.mode = "response.barplot")
```

```
## Error: object 'subnet.id' not found
```


### Color scale


```r
plot.scale(vis$breaks, vis$palette, two.sided = TRUE)
```

```
## Error: object 'vis' not found
```

