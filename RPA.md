# Robust Probabilistic Averaging (RPA)

[Robust Probabilistic Averaging (RPA)](http://bioconductor.org/packages/release/bioc/html/RPA.html) is a general-purpose algorithm for summarizing signal from multiple probes that observe the same target with varying degrees of Gaussian noise. RPA has particular applications in probe performance analytics and fully scalable preprocessing of short oligonucleotide gene expression microarray atlases involving tens of thousands of arrays. For details, see [Lahti et al. 2011](http://www.computer.org/csdl/trans/tb/2011/01/ttb2011010217-abs.html), [Lahti et al. 2012]().


### Standard Affymetrix preprocessing

Affymetrix CEL files are preprocessed with 'rpa' function. RPA takes as input is an AffyBatch object. This can be obtained from CEL files with the ReadAffy function of the affy package. The output is a standard ExpressionSet object, allowing downstream analysis with standard R/BioC tools. Standard support for alternative CDF environments is provided. 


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



### Fully scalable preprocessing with Bayesian online-learning 

RPA can be used for scalable preprocessing of arbitrarily large microarray collections based on Bayesian hyperparameter updates. To speed up processing, the intermediate results are saved to temporary files. To preprocess large CEL file collections, use:


```r
eset <- rpa.online(cel.files, save.batches.dir = ".")
```



### Probe performance analytics

RPA provides explicit estimates of probe affinity and noise:


```r
# Specify the probesets to investigate
sets <- geneNames(Dilution)[1:2]

# RPA probe parameters
rpa.results <- RPA.pointestimate(Dilution, sets)

# Table of probe affinity and variance parameters
probe.parameter.table <- probe.performance(rpa.results)
```


The precision \Sexpr{$\frac{1}{\taujSq}$}, can be used to quantify probe reliability. Comparison of probe-specific variances across probesets may benefit from probeset-specific normalization; see help(get.probe.noise.estimates) for details. Visualize the results with:


```r
dat <- plot(rpa.results, set = "1000_at", plots = "all")
```

![plot of chunk pa-visu](figure/pa-visu.png) 

```r
# dat <- plot(rpa.results, set = set, plots = 'data') dat <-
# plot(rpa.results, set = set, plots = 'toydata.comparison')
```



### Setting probe-specific priors

Prior information of the probes can be set by tuning the shape \Sexpr{$\alpha$} and scale \Sexpr{$\beta$} parameters of the inverse Gamma conjugate prior for the variances. If the 'priors' parameter is not given, non-informative priors will be given for the other probesets:


```r
priors <- list(alpha = NULL, beta = NULL, d = NULL)
set <- "1000_at"
priors$alpha <- 2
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
## R version 2.15.2 (2012-10-26)
## Platform: x86_64-unknown-linux-gnu (64-bit)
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
## [1] tcltk     parallel  stats     graphics  grDevices utils     datasets 
## [8] methods   base     
## 
## other attached packages:
##  [1] hgu95av2cdf_2.11.0   AnnotationDbi_1.20.3 svDialogs_0.9-52    
##  [4] svMisc_0.9-65        svGUI_0.9-53         microbiome_0.3.63   
##  [7] vegan_2.0-5          permute_0.7-0        RPA_1.14.0          
## [10] affydata_1.11.17     affy_1.36.0          Biobase_2.18.0      
## [13] BiocGenerics_0.4.0   reshape2_1.2.2       qvalue_1.32.0       
## [16] plyr_1.8             ggplot2_0.9.3        knitr_0.9           
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   colorspace_1.2-0     
##  [4] DBI_0.2-5             dichromat_1.2-4       digest_0.6.0         
##  [7] evaluate_0.4.3        formatR_0.7           grid_2.15.2          
## [10] gtable_0.1.2          IRanges_1.16.4        labeling_0.1         
## [13] lattice_0.20-10       MASS_7.3-22           munsell_0.4          
## [16] preprocessCore_1.20.0 proto_0.3-10          RColorBrewer_1.0-5   
## [19] RSQLite_0.11.2        scales_0.2.3          stats4_2.15.2        
## [22] stringr_0.6.2         tools_2.15.2          zlibbioc_1.4.0
```


