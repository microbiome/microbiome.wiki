### Multivariate (infinite) Gaussian mixture model

Fit and visualize Variational Dirichlet process multivariate infinite Gaussian mixture. This variational version has been partially written in C and it is relatively fast. Kindly cite [this article](http://bioinformatics.oxfordjournals.org/content/26/21/2713.short). Note that the implementation uses diagonal covariances on the Gaussian modes. The C code was partially derived from [Honkela et al. 2008](http://www.sciencedirect.com/science/article/pii/S0925231208000659).


```r
library(netresponse)

# Generate simulated data
res <- generate.toydata(Dim = 2)
```

```
## Error: unused argument(s) (Dim = 2)
```

```r
D <- res$data
component.means <- res$means
component.sds <- res$sds

# Fit the mixture
m <- mixture.model(D, mixture.method = "vdp", pca.basis = FALSE)
```

```
## Error: non-numeric matrix extent
```

```r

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

```
## Error: 'x' must be an array of at least two dimensions
```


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
```

```
## Error: could not find function "PlotMixtureUnivariate"
```

```r

print(p)
```

```
## Error: object 'value' not found
```



### Version information


```r
sessionInfo()
```

```
## R version 2.15.2 (2012-10-26)
## Platform: x86_64-unknown-linux-gnu (64-bit)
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
##  [1] tcltk     splines   grid      parallel  stats     graphics  grDevices
##  [8] utils     datasets  methods   base     
## 
## other attached packages:
##  [1] HITChipDB_0.3.77      RMySQL_0.9-3          preprocessCore_1.20.0
##  [4] DBI_0.2-5             microbiome_0.3.77     devtools_1.1         
##  [7] BiocInstaller_1.8.3   WGCNA_1.25-2          doParallel_1.0.1     
## [10] iterators_1.0.6       foreach_1.4.0         cluster_1.14.3       
## [13] Hmisc_3.10-1          survival_2.37-2       flashClust_1.01-2    
## [16] dynamicTreeCut_1.21   impute_1.32.0         vegan_2.0-6          
## [19] permute_0.7-0         svDialogs_0.9-54      svGUI_0.9-54         
## [22] reshape2_1.2.2        mixOmics_4.1-3        pheatmap_0.7.4       
## [25] rgl_0.93.928          netresponse_1.10.0    Rgraphviz_2.2.1      
## [28] reshape_0.8.4         plyr_1.8              RColorBrewer_1.0-5   
## [31] qvalue_1.32.0         minet_3.12.0          infotheo_1.1.1       
## [34] mclust_4.0            graph_1.36.2          ggplot2_0.9.3        
## [37] igraph0_0.5.6-2       dmt_0.8.10            MASS_7.3-23          
## [40] Matrix_1.0-11         lattice_0.20-13       mvtnorm_0.9-9994     
## [43] hgu95av2cdf_2.11.0    AnnotationDbi_1.20.3  RPA_1.14.0           
## [46] affydata_1.11.17      affy_1.36.1           Biobase_2.18.0       
## [49] BiocGenerics_0.4.0    knitr_1.1            
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0    codetools_0.2-8  colorspace_1.2-1 dichromat_2.0-0 
##  [5] digest_0.6.3     evaluate_0.4.3   formatR_0.7      gtable_0.1.2    
##  [9] httr_0.2         IRanges_1.16.5   labeling_0.1     memoise_0.1     
## [13] munsell_0.4      proto_0.3-10     RCurl_1.95-3     RSQLite_0.11.2  
## [17] scales_0.2.3     stats4_2.15.2    stringr_0.6.2    tools_2.15.2    
## [21] whisker_0.1      zlibbioc_1.4.0
```



