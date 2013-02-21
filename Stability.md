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
##  [1] grid      tcltk     splines   parallel  stats     graphics  grDevices
##  [8] utils     datasets  methods   base     
## 
## other attached packages:
##  [1] netresponse_1.10.0    Rgraphviz_2.2.1       mclust_4.0           
##  [4] graph_1.36.2          dmt_0.8.10            Matrix_1.0-11        
##  [7] mvtnorm_0.9-9994      HITChipDB_0.3.77      RMySQL_0.9-3         
## [10] preprocessCore_1.20.0 DBI_0.2-5             microbiome_0.3.77    
## [13] devtools_1.1          BiocInstaller_1.8.3   hgu95av2cdf_2.11.0   
## [16] AnnotationDbi_1.20.3  RColorBrewer_1.0-5    WGCNA_1.25-2         
## [19] doParallel_1.0.1      iterators_1.0.6       foreach_1.4.0        
## [22] reshape_0.8.4         cluster_1.14.3        Hmisc_3.10-1         
## [25] survival_2.37-2       flashClust_1.01-2     dynamicTreeCut_1.21  
## [28] impute_1.32.0         vegan_2.0-6           permute_0.7-0        
## [31] svDialogs_0.9-54      svGUI_0.9-54          RPA_1.14.0           
## [34] affydata_1.11.17      affy_1.36.1           Biobase_2.18.0       
## [37] BiocGenerics_0.4.0    reshape2_1.2.2        qvalue_1.32.0        
## [40] plyr_1.8              mixOmics_4.1-3        pheatmap_0.7.4       
## [43] lattice_0.20-13       rgl_0.93.928          igraph0_0.5.6-2      
## [46] minet_3.12.0          infotheo_1.1.1        MASS_7.3-23          
## [49] ggplot2_0.9.3         knitr_1.1            
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0    codetools_0.2-8  colorspace_1.2-1 dichromat_2.0-0 
##  [5] digest_0.6.3     evaluate_0.4.3   formatR_0.7      gtable_0.1.2    
##  [9] httr_0.2         IRanges_1.16.5   labeling_0.1     memoise_0.1     
## [13] munsell_0.4      proto_0.3-10     RCurl_1.95-3     RSQLite_0.11.2  
## [17] scales_0.2.3     stats4_2.15.2    stringr_0.6.2    tools_2.15.2    
## [21] whisker_0.1      zlibbioc_1.4.0
```


