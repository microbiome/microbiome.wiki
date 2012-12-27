### Stability analysis

Calculate stability (average Pearson correlation) across samples in the given phylotypes vs. samples matrix:


```r
library(microbiome)

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)

stability <- calculate.stability(genus.matrix.log10.simulated)$stability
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
##  [1] netresponse_1.11.01   Rgraphviz_1.34.2      reshape_0.8.4        
##  [4] RColorBrewer_1.0-5    minet_3.10.0          infotheo_1.1.0       
##  [7] mclust_4.0            graph_1.34.0          igraph0_0.5.5-2      
## [10] dmt_0.8.11            MASS_7.3-22           Matrix_1.0-9         
## [13] lattice_0.20-10       mvtnorm_0.9-9992      hgu95av2cdf_2.10.0   
## [16] AnnotationDbi_1.18.3  microbiome_0.3.63     vegan_2.0-4          
## [19] permute_0.7-0         svDialogs_0.9-52      svMisc_0.9-65        
## [22] svGUI_0.9-53          RPA_1.13.06           affydata_1.11.16     
## [25] reshape2_1.2.1        qvalue_1.30.0         preprocessCore_1.18.0
## [28] plyr_1.7.1            ggplot2_0.9.2.1       DBI_0.2-5            
## [31] affy_1.34.0           Biobase_2.16.0        BiocGenerics_0.2.0   
## [34] knitr_0.8            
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


