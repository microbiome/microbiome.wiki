### Histogram, density, and latent class estimates


```r
library(microbiome)
vec <- c(rnorm(100), rnorm(100, mean = 3))
p <- PhyloPlot(vec, title.text = "phylotype", xlab.text = "HITChip signal")
```

```
## Error: argument is of length zero
```

```r
print(p)
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'print': Error: object 'p' not found
```

