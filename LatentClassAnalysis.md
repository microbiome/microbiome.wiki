### Multivariate (infinite) Gaussian mixture model

Fit and visualize Variational Dirichlet process multivariate infinite Gaussian mixture. This variational version has been partially written in C and it is relatively fast. Kindly cite [this article](http://bioinformatics.oxfordjournals.org/content/26/21/2713.short). Note that the implementation uses diagonal covariances on the Gaussian modes. The C code was partially derived from [Honkela et al. 2008](http://www.sciencedirect.com/science/article/pii/S0925231208000659).


```r
library(netresponse)

# Generate simulated data
res <- generate.toydata(Dim = 2)
D <- res$data
component.means <- res$means
component.sds <- res$sds

# Fit the mixture
m <- mixture.model(D, mixture.method = "vdp", pca.basis = FALSE)

# Plot the data, and indicate estimated modes with colors.  If data
# dimensionality exceeds 2, the results are visualized on PCA projection
# (with pca.basis = TRUE the data is projected on PCA coordinates; without
# loss of information. This trick can help to avoid overlearning as the
# variational mixture relies on diagonal covariance matrices, so the
# ellipsoidal axes of the Gaussian modes are parallel to the coordinate
# axes.)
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
##  [1] grid      tcltk     parallel  stats     graphics  grDevices utils    
##  [8] datasets  methods   base     
## 
## other attached packages:
##  [1] netresponse_1.11.15 Rgraphviz_2.2.1     reshape_0.8.4      
##  [4] RColorBrewer_1.0-5  minet_3.12.0        mclust_4.0         
##  [7] graph_1.36.0        infotheo_1.1.0      igraph0_0.5.5-3    
## [10] dmt_0.8.10          MASS_7.3-22         Matrix_1.0-10      
## [13] lattice_0.20-13     mvtnorm_0.9-9993    googleVis_0.3.0    
## [16] RJSONIO_1.0-1       svDialogs_0.9-52    svMisc_0.9-65      
## [19] svGUI_0.9-53        microbiome_0.3.64   vegan_2.0-5        
## [22] permute_0.7-0       RPA_1.15.11         affydata_1.11.17   
## [25] affy_1.36.0         Biobase_2.18.0      BiocGenerics_0.4.0 
## [28] reshape2_1.2.1      qvalue_1.32.0       plyr_1.7.1         
## [31] ggplot2_0.9.2.1     knitr_0.8          
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   colorspace_1.2-0     
##  [4] dichromat_1.2-4       digest_0.5.2          evaluate_0.4.2       
##  [7] formatR_0.6           gtable_0.1.1          labeling_0.1         
## [10] memoise_0.1           munsell_0.4           preprocessCore_1.20.0
## [13] proto_0.3-9.2         scales_0.2.2          stats4_2.15.2        
## [16] stringr_0.6.1         tools_2.15.2          zlibbioc_1.4.0
```



