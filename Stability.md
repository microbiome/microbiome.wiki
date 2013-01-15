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
##  [1] hgu95av2cdf_2.11.0   AnnotationDbi_1.20.2 netresponse_1.11.15 
##  [4] Rgraphviz_2.2.1      reshape_0.8.4        RColorBrewer_1.0-5  
##  [7] minet_3.12.0         mclust_4.0           graph_1.36.0        
## [10] infotheo_1.1.0       igraph0_0.5.5-3      dmt_0.8.10          
## [13] MASS_7.3-22          Matrix_1.0-10        lattice_0.20-13     
## [16] mvtnorm_0.9-9993     googleVis_0.3.0      RJSONIO_1.0-1       
## [19] svDialogs_0.9-52     svMisc_0.9-65        svGUI_0.9-53        
## [22] microbiome_0.3.64    vegan_2.0-5          permute_0.7-0       
## [25] RPA_1.15.11          affydata_1.11.17     affy_1.36.0         
## [28] Biobase_2.18.0       BiocGenerics_0.4.0   reshape2_1.2.1      
## [31] qvalue_1.32.0        plyr_1.7.1           ggplot2_0.9.2.1     
## [34] knitr_0.8           
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   colorspace_1.2-0     
##  [4] DBI_0.2-5             dichromat_1.2-4       digest_0.5.2         
##  [7] evaluate_0.4.2        formatR_0.6           gtable_0.1.1         
## [10] IRanges_1.16.3        labeling_0.1          memoise_0.1          
## [13] munsell_0.4           preprocessCore_1.20.0 proto_0.3-9.2        
## [16] RSQLite_0.11.2        scales_0.2.2          stats4_2.15.2        
## [19] stringr_0.6.1         tools_2.15.2          zlibbioc_1.4.0
```


