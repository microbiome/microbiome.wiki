### Stability analysis

Calculate stability (average Pearson correlation) across samples in the given phylotypes vs. samples matrix:


```r
library(microbiome)
```

```
##      Package    LibPath                                        Item      
## [1,] "affydata" "/home/lei/R/x86_64-pc-linux-gnu-library/2.15" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
```

```
## ==========================================================================
## *
## *  Package WGCNA 1.26 loaded.
## *
## *    Important note: It appears that your system supports multi-threading,
## *    but it is not enabled within WGCNA in R. 
## *    To allow multi-threading within WGCNA with all available cores, use 
## *
## *          allowWGCNAThreads()
## *
## *    within R. Use disableWGCNAThreads() to disable threading if necessary.
## *    Alternatively, set the following environment variable on your system:
## *
## *          ALLOW_WGCNA_THREADS=<number_of_processors>
## *
## *    for example 
## *
## *          ALLOW_WGCNA_THREADS=12
## *
## *    To set the environment variable in linux bash shell, type 
## *
## *           export ALLOW_WGCNA_THREADS=12
## *
## *     before running R. Other operating systems or shells will
## *     have a similar command to achieve the same aim.
## *
## ==========================================================================
```

```r

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Warning: cannot open file
## '/home/lei/R/x86_64-pc-linux-gnu-library/2.15/microbiome/extdata/L2-frpa.tab':
## No such file or directory
```

```
## Error: cannot open the connection
```

```r

stability <- calculate.stability(genus.matrix.log10.simulated)$stability
```

```
## Error: object 'genus.matrix.log10.simulated' not found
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
## [1] splines   parallel  stats     graphics  grDevices utils     datasets 
## [8] methods   base     
## 
## other attached packages:
##  [1] microbiome_0.3.85   WGCNA_1.26          doParallel_1.0.1   
##  [4] iterators_1.0.6     foreach_1.4.0       reshape_0.8.4      
##  [7] cluster_1.14.3      Hmisc_3.10-1        survival_2.37-4    
## [10] flashClust_1.01-2   dynamicTreeCut_1.21 impute_1.32.0      
## [13] vegan_2.0-6         permute_0.7-0       svDialogs_0.9-54   
## [16] svGUI_0.9-54        RPA_1.15.40         affydata_1.11.17   
## [19] affy_1.36.1         Biobase_2.18.0      BiocGenerics_0.4.0 
## [22] reshape2_1.2.2      qvalue_1.32.0       plyr_1.8           
## [25] mixOmics_4.1-4      pheatmap_0.7.4      lattice_0.20-13    
## [28] rgl_0.93.928        igraph0_0.5.6-2     minet_3.12.0       
## [31] infotheo_1.1.1      MASS_7.3-23         ggplot2_0.9.3.1    
## [34] knitr_1.1          
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   codetools_0.2-8      
##  [4] colorspace_1.2-1      dichromat_2.0-0       digest_0.6.3         
##  [7] evaluate_0.4.3        formatR_0.7           grid_2.15.3          
## [10] gtable_0.1.2          labeling_0.1          munsell_0.4          
## [13] preprocessCore_1.20.0 proto_0.3-10          RColorBrewer_1.0-5   
## [16] scales_0.2.3          stringr_0.6.2         tcltk_2.15.3         
## [19] tools_2.15.3          zlibbioc_1.4.0
```


