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
## Error: object 'Var1' not found
```



### Version information


```r
sessionInfo()
```

```
## R version 2.15.2 (2012-10-26)
## Platform: x86_64-pc-linux-gnu (64-bit)
## 
## locale:
##  [1] LC_CTYPE=en_GB.UTF-8       LC_NUMERIC=C              
##  [3] LC_TIME=en_GB.UTF-8        LC_COLLATE=en_GB.UTF-8    
##  [5] LC_MONETARY=en_GB.UTF-8    LC_MESSAGES=en_GB.UTF-8   
##  [7] LC_PAPER=C                 LC_NAME=C                 
##  [9] LC_ADDRESS=C               LC_TELEPHONE=C            
## [11] LC_MEASUREMENT=en_GB.UTF-8 LC_IDENTIFICATION=C       
## 
## attached base packages:
##  [1] grid      tcltk     parallel  stats     graphics  grDevices utils    
##  [8] datasets  methods   base     
## 
## other attached packages:
##  [1] googleVis_0.2.17      RJSONIO_0.98-1        netresponse_1.11.01  
##  [4] Rgraphviz_1.34.2      reshape_0.8.4         RColorBrewer_1.0-5   
##  [7] minet_3.10.0          infotheo_1.1.0        mclust_4.0           
## [10] graph_1.34.0          igraph0_0.5.5-2       dmt_0.8.11           
## [13] MASS_7.3-22           Matrix_1.0-9          lattice_0.20-10      
## [16] mvtnorm_0.9-9992      hgu95av2cdf_2.10.0    AnnotationDbi_1.18.3 
## [19] microbiome_0.3.63     vegan_2.0-4           permute_0.7-0        
## [22] svDialogs_0.9-52      svMisc_0.9-65         svGUI_0.9-53         
## [25] RPA_1.13.06           affydata_1.11.16      reshape2_1.2.1       
## [28] qvalue_1.30.0         preprocessCore_1.18.0 plyr_1.7.1           
## [31] ggplot2_0.9.2.1       DBI_0.2-5             affy_1.34.0          
## [34] Biobase_2.16.0        BiocGenerics_0.2.0    knitr_0.8            
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.24.0       BiocInstaller_1.4.7 colorspace_1.1-1   
##  [4] dichromat_1.2-4     digest_0.5.2        evaluate_0.4.2     
##  [7] formatR_0.6         gtable_0.1.1        IRanges_1.14.4     
## [10] labeling_0.1        memoise_0.1         munsell_0.4        
## [13] proto_0.3-9.2       RSQLite_0.11.1      scales_0.2.2       
## [16] stats4_2.15.2       stringr_0.6.1       tools_2.15.2       
## [19] zlibbioc_1.2.0
```



