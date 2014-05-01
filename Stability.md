### Stability analysis within group of samples

Calculate stability as the average correlation between samples and their mean for a given phylotypes vs. samples matrix:


```r
library(microbiome)

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "oligo", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)

# Stability:
stability <- estimate.stability(genus.matrix.log10.simulated)$stability
```


### Stability analysis in time

Calculate correlations between time points 1 and 2 for each subject,
then calculate stability as the average correlation of these
subject-specific correlations. Done as above, but instead of one
matrix, give two matrices as input. These are phylotypes vs. samples
matrices and correspond to time points 1 and 2, respectively. The rows
(phylotypes) and columns (subjects) should be in the same order in
both matrices.



### Version information


```r
sessionInfo()
```

```
## R version 3.0.2 (2013-09-25)
## Platform: x86_64-pc-linux-gnu (64-bit)
## 
## locale:
##  [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
##  [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
##  [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
##  [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
##  [9] LC_ADDRESS=C               LC_TELEPHONE=C            
## [11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       
## 
## attached base packages:
## [1] stats     graphics  grDevices utils     datasets  methods   base     
## 
## other attached packages:
## [1] microbiome_0.99.18 vegan_2.0-10       lattice_0.20-29   
## [4] permute_0.8-3      knitr_1.5         
## 
## loaded via a namespace (and not attached):
##  [1] colorspace_1.2-4 df2json_0.0.2    digest_0.6.4     evaluate_0.5.3  
##  [5] formatR_0.10     ggplot2_0.9.3.1  grid_3.0.2       gtable_0.1.2    
##  [9] MASS_7.3-31      munsell_0.4.2    plyr_1.8.1       proto_0.3-10    
## [13] Rcpp_0.11.1      reshape2_1.4     rjson_0.2.13     scales_0.2.4    
## [17] stringr_0.6.2    tools_3.0.2
```


