### Univariate Gaussian mixture model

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


### Multivariate Gaussian mixture model

Fit and visualize Variational Dirichlet process multivariate infinite Gaussian mixture. This variational version has been partially written in C and it is a particularly fast implementation of an infinite Gaussian mixture model. Kindly cite [this article](http://bioinformatics.oxfordjournals.org/content/26/21/2713.short). Note that the implementation uses diagonal covariances on the Gaussian modes. The C code is partially derived from [Honkela et al. 2008](http://www.sciencedirect.com/science/article/pii/S0925231208000659).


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
##  [1] splines   tcltk     parallel  grid      stats     graphics  grDevices
##  [8] utils     datasets  methods   base     
## 
## other attached packages:
##  [1] googleVis_0.3.0       RJSONIO_1.0-1         microbiome_0.3.59    
##  [4] WGCNA_1.23-1          cluster_1.14.3        Hmisc_3.10-1         
##  [7] survival_2.36-14      flashClust_1.01-2     dynamicTreeCut_1.21  
## [10] impute_1.32.0         vegan_2.0-5           permute_0.7-0        
## [13] svDialogs_0.9-52      svMisc_0.9-65         svGUI_0.9-53         
## [16] RPA_1.15.11           affydata_1.11.17      R2HTML_2.2           
## [19] reshape2_1.2.1        preprocessCore_1.20.0 outliers_0.14        
## [22] nlme_3.1-105          netresponse_1.11.11   Rgraphviz_2.2.1      
## [25] reshape_0.8.4         plyr_1.7.1            RColorBrewer_1.0-5   
## [28] qvalue_1.32.0         mclust_4.0            graph_1.36.0         
## [31] dmt_0.8.10            Matrix_1.0-10         mvtnorm_0.9-9993     
## [34] mixOmics_4.0-2        pheatmap_0.7.3        lattice_0.20-10      
## [37] rgl_0.92.894          igraph0_0.5.5-3       minet_3.12.0         
## [40] infotheo_1.1.0        limma_3.14.1          gplots_2.11.0        
## [43] MASS_7.3-22           KernSmooth_2.23-8     caTools_1.13         
## [46] bitops_1.0-4.1        gdata_2.12.0          gtools_2.7.0         
## [49] fields_6.7            spam_0.29-2           DBI_0.2-5            
## [52] brew_1.0-6            affy_1.36.0           Biobase_2.18.0       
## [55] BiocGenerics_0.4.0    ggplot2_0.9.2.1       knitr_0.8            
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0       BiocInstaller_1.8.3 colorspace_1.2-0   
##  [4] dichromat_1.2-4     digest_0.5.2        evaluate_0.4.2     
##  [7] formatR_0.6         gtable_0.1.1        labeling_0.1       
## [10] memoise_0.1         munsell_0.4         proto_0.3-9.2      
## [13] scales_0.2.2        stats4_2.15.2       stringr_0.6.1      
## [16] tools_2.15.2        zlibbioc_1.4.0
```



