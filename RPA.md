# Robust Probabilistic Averaging (RPA)

[Robust Probabilistic Averaging (RPA)](http://bioconductor.org/packages/release/bioc/html/RPA.html) is a probabilistic algorithm for summarizing signals across multiple probes that observe the same target with varying degrees of Gaussian noise. RPA has particular applications in probe performance analytics and fully scalable preprocessing of short oligonucleotide gene expression microarray atlases involving tens of thousands of arrays. For details, see [Lahti et al. 2011](http://www.computer.org/csdl/trans/tb/2011/01/ttb2011010217-abs.html), [Lahti et al. 2012](http://arxiv.org/abs/1212.5932).


### Fully scalable preprocessing for Affymetrix expression atlases 

RPA provides tools for fully scalable preprocessing of large microarray collections based on Bayesian hyperparameter updates. To speed up processing, the intermediate results are saved to temporary files. To preprocess large CEL file collections, use:


```r
eset <- rpa.online(cel.files = cel.files, save.batches.dir = ".")
```



### Standard Affymetrix preprocessing

RPA is a state-of-the-art approach for standard preprocessing of Affymetrix and other sources of short oligonucleotide array data. To preprocess Affymetrix CEL files, use the 'rpa' function. This takes as input an AffyBatch object, obtained from CEL files with the ReadAffy function of the affy package. Standard support for alternative CDF environments is provided. The output is a standard ExpressionSet object, allowing downstream analysis with standard R/BioC tools. The following example illustrates rpa with the Dilution example data: 


```r
# Load RPA
library(RPA)

# Load example data (Dilution affybatch)
require(affy)
require(affydata)
data(Dilution)

# Preprocess the example affybatch
eset <- rpa(Dilution)
```

```
## 
## The downloaded source packages are in
## 	'/tmp/RtmpyB8Hcz/downloaded_packages'
```



### Probe performance analytics

Explicit estimates of probe affinity and noise are obtained and visualized as follows:


```r
# Specify the probesets to investigate
sets <- geneNames(Dilution)[1:2]

# RPA probe parameters
rpa.results <- RPA.pointestimate(Dilution, sets)

# Table of probe affinity and variance parameters
probe.parameter.table <- probe.performance(rpa.results)

# plots options: 'all', 'data', 'toydata.comparison'
dat <- plot(rpa.results, set = "1000_at", plots = "all")
```

![plot of chunk pa-noise](figure/pa-noise.png) 



### Setting probe-specific priors

Prior information of the probes can be set by tuning the shape $\alpha$ and scale \Sexpr{$\beta$} parameters of the inverse Gamma conjugate prior for the variances. If the 'priors' parameter is not given, non-informative priors will be given for the other probesets:


```r
set <- "1000_at"
priors <- list(alpha = 2, beta = NULL)
priors$beta[[set]] <- rep(1, 16)
probe.index <- 5
priors$beta[[set]][[probe.index]] <- 3
rpa.results <- RPA.pointestimate(Dilution, sets, priors = priors)
```


### General usage
 
To preprocess other sources of short oligonucleotide array data or analogous multi-sensor observations, use the general function


```r
S <- t(pm(Dilution, "1000_at"))
res <- rpa.fit(S)
```



### Version information


```r
sessionInfo()
```

```
## R version 2.15.1 (2012-06-22)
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
##  [1] grid      splines   tcltk     parallel  stats     graphics  grDevices
##  [8] utils     datasets  methods   base     
## 
## other attached packages:
##  [1] hgu95av2cdf_2.11.0   AnnotationDbi_1.20.3 netresponse_1.11.19 
##  [4] Rgraphviz_2.2.1      RColorBrewer_1.0-5   mclust_4.0          
##  [7] graph_1.36.1         dmt_0.8.10           Matrix_1.0-10       
## [10] mvtnorm_0.9-9994     microbiome_0.3.66    WGCNA_1.25-2        
## [13] doParallel_1.0.1     iterators_1.0.6      foreach_1.4.0       
## [16] reshape_0.8.4        cluster_1.14.2       Hmisc_3.10-1        
## [19] survival_2.36-14     flashClust_1.01-2    dynamicTreeCut_1.21 
## [22] impute_1.32.0        vegan_2.0-5          permute_0.7-0       
## [25] svDialogs_0.9-52     svMisc_0.9-65        svGUI_0.9-53        
## [28] RPA_1.15.13          affydata_1.11.17     affy_1.36.0         
## [31] Biobase_2.18.0       BiocGenerics_0.4.0   reshape2_1.2.2      
## [34] qvalue_1.32.0        plyr_1.8             multicore_0.1-7     
## [37] mixOmics_4.0-2       pheatmap_0.7.4       lattice_0.20-6      
## [40] rgl_0.92.894         igraph0_0.5.6-2      minet_3.12.0        
## [43] infotheo_1.1.1       MASS_7.3-23          ggplot2_0.9.3       
## [46] knitr_0.9           
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   codetools_0.2-8      
##  [4] colorspace_1.2-0      DBI_0.2-5             dichromat_1.2-4      
##  [7] digest_0.6.0          evaluate_0.4.3        formatR_0.7          
## [10] gtable_0.1.2          IRanges_1.16.4        labeling_0.1         
## [13] munsell_0.4           preprocessCore_1.20.0 proto_0.3-10         
## [16] RSQLite_0.11.2        scales_0.2.3          stats4_2.15.1        
## [19] stringr_0.6.2         tools_2.15.1          zlibbioc_1.4.0
```


