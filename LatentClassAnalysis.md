### Multivariate (infinite) Gaussian mixture model

Fit and visualize Variational Dirichlet process multivariate infinite Gaussian mixture. This variational version has been partially written in C and it is relatively fast. Kindly cite [this article](http://bioinformatics.oxfordjournals.org/content/26/21/2713.short). Note that the implementation uses diagonal covariances on the Gaussian modes. The C code was partially derived from [Honkela et al. 2008](http://www.sciencedirect.com/science/article/pii/S0925231208000659).


```r
library(netresponse)

# Generate simulated data
res <- generate.toydata(Dim = 2)
D <- res$data
component.means <- res$means
component.sds   <- res$sds

# Fit the mixture
m <- mixture.model(D, mixture.method = "vdp", pca.basis = FALSE)

# Plot the data, and indicate estimated modes with colors. 
# If data dimensionality exceeds 2, 
# the results are visualized on PCA projection
# (with pca.basis = TRUE the data is projected on PCA coordinates;
# without loss of information. This trick can help to avoid overlearning 
# as the variational mixture relies
# on diagonal covariance matrices, so the ellipsoidal axes of the 
# Gaussian modes are parallel to the coordinate axes.)
p <- PlotMixtureMultivariate(D, means = m$mu, sds = m$sd, ws = m$w, modes = apply(m$qofz,1,which.max))
```

![plot of chunk LCA2](figure/LCA2-1.png) 

### Univariate (infinite) Gaussian mixture model

Fit and visualize Variational Dirichlet process univariate infinite Gaussian mixture. Kindly cite [this article](http://bioinformatics.oxfordjournals.org/content/26/21/2713.short).


```r
library(netresponse)

# Generate simulated bimodal univariate data
x <- c(rnorm(200), rnorm(200, mean = 5))

# Variational Dirichlet process univariate Gaussian mixture
m <- mixture.model(x, mixture.method = "vdp", max.responses = 10) 

# Plot the data and estimated modes
p <- PlotMixtureUnivariate(x, means = m$mu, sds = m$sd, ws = m$w, binwidth = 0.1, qofz = m$qofz)

print(p)
```

![plot of chunk LCA1](figure/LCA1-1.png) 


### Version information


```r
sessionInfo()
```

```
## R version 3.1.2 (2014-10-31)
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
##  [1] grid      parallel  stats4    stats     graphics  grDevices utils    
##  [8] datasets  methods   base     
## 
## other attached packages:
##  [1] netresponse_1.17.15  mclust_4.4           minet_3.24.0        
##  [4] Rgraphviz_2.10.0     graph_1.44.1         googleVis_0.5.8     
##  [7] ggplot2_1.0.0        microbiome_0.99.38   AnnotationDbi_1.28.1
## [10] GenomeInfoDb_1.2.4   IRanges_2.0.1        S4Vectors_0.4.0     
## [13] Biobase_2.26.0       BiocGenerics_0.12.1  RSQLite_1.0.0       
## [16] DBI_0.3.1            reshape_0.8.5        vegan_2.2-1         
## [19] lattice_0.20-30      permute_0.8-3        e1071_1.6-4         
## [22] knitr_1.9           
## 
## loaded via a namespace (and not attached):
##  [1] acepack_1.3-3.3       ade4_1.6-2            boot_1.3-15          
##  [4] class_7.3-12          cluster_2.0.1         codetools_0.2-11     
##  [7] colorspace_1.2-6      devtools_1.7.0        df2json_0.0.2        
## [10] digest_0.6.8          dmt_0.8.20            doParallel_1.0.8     
## [13] dynamicTreeCut_1.62   earlywarnings_1.1.19  evaluate_0.5.5       
## [16] fastcluster_1.1.16    fields_8.2-1          foreach_1.4.2        
## [19] foreign_0.8-63        formatR_1.0           Formula_1.2-0        
## [22] GO.db_3.0.0           gtable_0.1.2          Hmisc_3.15-0         
## [25] igraph_0.7.1          impute_1.40.0         iterators_1.0.7      
## [28] Kendall_2.2           KernSmooth_2.23-14    labeling_0.3         
## [31] latticeExtra_0.6-26   lmtest_0.9-33         maps_2.3-9           
## [34] maptree_1.4-7         MASS_7.3-39           Matrix_1.1-5         
## [37] matrixStats_0.14.0    mgcv_1.8-5            mixOmics_5.0-3       
## [40] moments_0.14          munsell_0.4.2         mvtnorm_1.0-2        
## [43] nlme_3.1-120          nnet_7.3-9            nortest_1.0-3        
## [46] pheatmap_1.0.2        plyr_1.8.1            preprocessCore_1.28.0
## [49] proto_0.3-10          quadprog_1.5-5        qvalue_1.43.0        
## [52] RColorBrewer_1.1-2    Rcpp_0.11.5           reshape2_1.4.1       
## [55] RGCCA_2.0             rgl_0.95.1201         rjson_0.2.15         
## [58] RJSONIO_1.3-0         rpart_4.1-9           scales_0.2.4         
## [61] som_0.3-5             spam_1.0-1            splines_3.1.2        
## [64] stringr_0.6.2         survival_2.38-1       tgp_2.4-11           
## [67] tools_3.1.2           tseries_0.10-34       WGCNA_1.43           
## [70] zoo_1.7-11
```


