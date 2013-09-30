### Stability analysis within group of samples

Calculate stability as the average correlation between samples and their mean for a given phylotypes vs. samples matrix:


```r
library(microbiome)
```

```
##      Package    LibPath                                Item      
## [1,] "affydata" "/home/antagomir/bin/R-2.15.2/library" "Dilution"
##      Title                        
## [1,] "AffyBatch instance Dilution"
```

```
## ==========================================================================
## *
## *  Package WGCNA 1.27.1 loaded.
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
## *          ALLOW_WGCNA_THREADS=4
## *
## *    To set the environment variable in linux bash shell, type 
## *
## *           export ALLOW_WGCNA_THREADS=4
## *
## *     before running R. Other operating systems or shells will
## *     have a similar command to achieve the same aim.
## *
## ==========================================================================
```

```r

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "oligo", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)

# Stability:
stability <- calculate.stability(genus.matrix.log10.simulated)$stability
```


### Stability analysis in time

Calculate correlations between time points 1 and 2 for each subject,
then calculate stability as the average correlation of these
subject-specific correlations. Done as above, but instead of one
matrix, give two matrices as input. These are phylotypes vs. samples
matrices and correspond to time points 1 and 2, respectively. The rows
(phylotypes) and columns (subjects) should be in the same order in
both matrices.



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
##  [1] microbiome_0.4.26   WGCNA_1.27-1        doParallel_1.0.3   
##  [4] iterators_1.0.6     foreach_1.4.1       reshape_0.8.4      
##  [7] cluster_1.14.4      Hmisc_3.12-2        Formula_1.1-1      
## [10] survival_2.37-4     flashClust_1.01-2   dynamicTreeCut_1.21
## [13] impute_1.32.0       vegan_2.0-8         permute_0.7-0      
## [16] svDialogs_0.9-54    svGUI_0.9-54        RPA_1.17.0         
## [19] affydata_1.11.17    affy_1.36.1         Biobase_2.18.0     
## [22] BiocGenerics_0.4.0  reshape2_1.2.2      qvalue_1.32.0      
## [25] plyr_1.8            mixOmics_4.1-4      pheatmap_0.7.4     
## [28] lattice_0.20-15     rgl_0.93.952        igraph0_0.5.7      
## [31] minet_3.12.0        infotheo_1.1.1      MASS_7.3-23        
## [34] ggplot2_0.9.3.1     fastcluster_1.1.11  knitr_1.2          
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   codetools_0.2-8      
##  [4] colorspace_1.2-2      dichromat_2.0-0       digest_0.6.3         
##  [7] evaluate_0.4.4        formatR_0.9           grid_2.15.2          
## [10] gtable_0.1.2          labeling_0.2          munsell_0.4.2        
## [13] preprocessCore_1.20.0 proto_0.3-10          RColorBrewer_1.0-5   
## [16] rpart_4.1-1           scales_0.2.3          stringr_0.6.2        
## [19] tcltk_2.15.2          tools_2.15.2          zlibbioc_1.4.0
```


