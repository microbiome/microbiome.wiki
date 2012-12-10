
### Multivariate (infinite) Gaussian mixture model

Fit and visualize Variational Dirichlet process multivariate infinite Gaussian mixture. This variational version has been partially written in C and it is relatively fast. Kindly cite [this article](http://bioinformatics.oxfordjournals.org/content/26/21/2713.short). Note that the implementation uses diagonal covariances on the Gaussian modes. The C code was partially derived from [Honkela et al. 2008](http://www.sciencedirect.com/science/article/pii/S0925231208000659).


```r
library(netresponse)

# Generate simulated data with three Gaussian modes
set.seed(3488400)
Ns <- 200
Nd <- 2
D <- rbind(matrix(rnorm(Ns * Nd, mean = 0), ncol = Nd), matrix(rnorm(Ns * Nd, 
    mean = 3), ncol = Nd), cbind(rnorm(Ns, mean = -3), rnorm(Ns, mean = 3)))

# Fit the mixture
m <- mixture.model(D, mixture.method = "vdp", pca.basis = FALSE)

# Plot the data and estimated modes. If data dimensionality exceeds 2, the
# results are visualized on PCA projection (with pca.basis = TRUE the data
# is projected on PCA coordinates; without loss of information. This trick
# can help to avoid overlearning as the variational mixture relies on
# diagonal covariance matrices, so the ellipsoidal axes of the Gaussian
# modes are parallel to the coordinate axes.)
p <- PlotMixtureMultivariate(D, means = m$mu, sds = m$sd, ws = m$w, modes = apply(m$qofz, 
    1, which.max))
```

![plot of chunk LCA2](figure/LCA2.png) 


### Univariate (infinite) Gaussian mixture model

Fit and visualize Variational Dirichlet process univariate infinite Gaussian mixture. Kindly cite [this article](http://bioinformatics.oxfordjournals.org/content/26/21/2713.short).


```r
library(netresponse)

# Generate simulated bimodal univariate data
x <- c(rnorm(200), rnorm(200, mean = 5))

# Variational Dirichlet process univariate Gaussian mixture
m <- mixture.model(x, mixture.method = "vdp", max.responses = 10)

# Plot the data and estimated modes
p <- PlotMixtureUnivariate(x, means = m$mu, sds = m$sd, ws = m$w, binwidth = 0.1, 
    qofz = m$qofz)

print(p)
```

![plot of chunk LCA1](figure/LCA1.png) 



### Version information


```r
sessionInfo()
```

```
## R version 2.15.2 (2012-10-26)
## Platform: x86_64-pc-linux-gnu (64-bit)
## 
## locale:
##  [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
##  [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
##  [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
##  [7] LC_PAPER=C                 LC_NAME=C                 
##  [9] LC_ADDRESS=C               LC_TELEPHONE=C            
## [11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       
## 
## attached base packages:
## [1] grid      parallel  stats     graphics  grDevices utils     datasets 
## [8] methods   base     
## 
## other attached packages:
##  [1] netresponse_1.11.12 Rgraphviz_2.2.1     reshape_0.8.4      
##  [4] plyr_1.7.1          RColorBrewer_1.0-5  qvalue_1.32.0      
##  [7] minet_3.12.0        mclust_4.0          graph_1.36.0       
## [10] ggplot2_0.9.2.1     infotheo_1.1.0      igraph0_0.5.5-3    
## [13] dmt_0.8.10          MASS_7.3-22         Matrix_1.0-10      
## [16] lattice_0.20-10     mvtnorm_0.9-9993    knitr_0.8          
## 
## loaded via a namespace (and not attached):
##  [1] BiocGenerics_0.4.0 colorspace_1.2-0   dichromat_1.2-4   
##  [4] digest_0.5.2       evaluate_0.4.2     formatR_0.6       
##  [7] gtable_0.1.1       labeling_0.1       memoise_0.1       
## [10] munsell_0.4        proto_0.3-9.2      reshape2_1.2.1    
## [13] scales_0.2.2       stats4_2.15.2      stringr_0.6.1     
## [16] tcltk_2.15.2       tools_2.15.2
```



