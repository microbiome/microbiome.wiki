### Stability analysis

Calculate stability (average Pearson correlation) across samples in the given phylotypes vs. samples matrix:


```r
library(microbiome)

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)

stability <- calculate.stability(genus.matrix.log10.simulated)$stability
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
## [1] splines   parallel  stats     graphics  grDevices utils     datasets 
## [8] methods   base     
## 
## other attached packages:
##  [1] googleVis_0.3.3     RJSONIO_1.0-1       microbiome_0.3.87  
##  [4] WGCNA_1.26          doParallel_1.0.1    iterators_1.0.6    
##  [7] foreach_1.4.0       reshape_0.8.4       cluster_1.14.3     
## [10] Hmisc_3.10-1        survival_2.37-4     flashClust_1.01-2  
## [13] dynamicTreeCut_1.21 impute_1.32.0       vegan_2.0-6        
## [16] permute_0.7-0       svDialogs_0.9-54    svGUI_0.9-54       
## [19] RPA_1.14.0          affydata_1.11.17    affy_1.36.1        
## [22] Biobase_2.18.0      BiocGenerics_0.4.0  reshape2_1.2.2     
## [25] qvalue_1.32.0       plyr_1.8            mixOmics_4.1-4     
## [28] pheatmap_0.7.4      lattice_0.20-13     rgl_0.93.928       
## [31] igraph0_0.5.6-2     minet_3.12.0        infotheo_1.1.1     
## [34] MASS_7.3-23         ggplot2_0.9.3.1     knitr_1.1          
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   codetools_0.2-8      
##  [4] colorspace_1.2-1      dichromat_2.0-0       digest_0.6.3         
##  [7] evaluate_0.4.3        formatR_0.7           grid_2.15.2          
## [10] gtable_0.1.2          labeling_0.1          munsell_0.4          
## [13] preprocessCore_1.20.0 proto_0.3-10          RColorBrewer_1.0-5   
## [16] scales_0.2.3          stringr_0.6.2         tcltk_2.15.2         
## [19] tools_2.15.2          zlibbioc_1.4.0
```


