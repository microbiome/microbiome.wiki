### Histogram, density, and latent class estimates


```r
library(microbiome)
vec <- c(rnorm(100), rnorm(100, mean = 5))
p <- PhyloPlot(vec, title.text = "phylotype", xlab.text = "HITChip signal")
```

```
## Error: argument is of length zero
```

```r
print(p$plot)
```

![plot of chunk visu-example3](figure/visu-example3.png) 

