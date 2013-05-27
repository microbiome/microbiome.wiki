### Stability analysis

Calculate stability (average Pearson correlation) across samples in the given phylotypes vs. samples matrix:


```r
library(microbiome)

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "oligo", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)

# Stability: average correlation between samples within the group
# (excluding self-correlations)
stability <- calculate.stability(genus.matrix.log10.simulated)$stability
```


### Version information


```r
sessionInfo()
```

```
## R version 2.15.3 (2013-03-01)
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
##  [1] grid      splines   parallel  stats     graphics  grDevices utils    
##  [8] datasets  methods   base     
## 
## other attached packages:
##  [1] googleVis_0.4.2     netresponse_1.13.07 Rgraphviz_2.2.1    
##  [4] RColorBrewer_1.0-5  mclust_4.1          graph_1.36.2       
##  [7] dmt_0.8.10          Matrix_1.0-12       mvtnorm_0.9-9994   
## [10] microbiome_0.4.17   WGCNA_1.27-1        doParallel_1.0.1   
## [13] iterators_1.0.6     foreach_1.4.0       reshape_0.8.4      
## [16] cluster_1.14.4      Hmisc_3.10-1.1      survival_2.37-4    
## [19] flashClust_1.01-2   dynamicTreeCut_1.21 impute_1.32.0      
## [22] vegan_2.0-7         permute_0.7-0       svDialogs_0.9-54   
## [25] svGUI_0.9-54        RPA_1.15.38         affydata_1.11.17   
## [28] affy_1.36.1         Biobase_2.18.0      BiocGenerics_0.4.0 
## [31] reshape2_1.2.2      qvalue_1.32.0       plyr_1.8           
## [34] mixOmics_4.1-4      pheatmap_0.7.4      lattice_0.20-15    
## [37] rgl_0.93.935        igraph0_0.5.7       minet_3.12.0       
## [40] infotheo_1.1.1      MASS_7.3-23         ggplot2_0.9.3.1    
## [43] fastcluster_1.1.9   knitr_1.2          
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   codetools_0.2-8      
##  [4] colorspace_1.2-2      dichromat_2.0-0       digest_0.6.3         
##  [7] evaluate_0.4.3        formatR_0.7           gtable_0.1.2         
## [10] labeling_0.1          munsell_0.4           preprocessCore_1.20.0
## [13] proto_0.3-10          RJSONIO_1.0-3         scales_0.2.3         
## [16] stats4_2.15.3         stringr_0.6.2         tcltk_2.15.3         
## [19] tools_2.15.3          zlibbioc_1.4.0
```


