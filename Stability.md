### Stability analysis within group of samples

Calculate stability as the average correlation between samples and their mean for a given phylotypes vs. samples matrix:


```r
library(microbiome)

data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "oligo",		
			     	  	      method = "frpa", 
			                    data.dir = data.directory, 
			     	      	       log10 = TRUE)  

# Stability: 
stability <- estimate.stability(genus.matrix.log10.simulated)$stability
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
## R version 3.1.1 (2014-07-10)
## Platform: x86_64-pc-linux-gnu (64-bit)
## 
## locale:
##  [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
##  [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
##  [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
##  [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
##  [9] LC_ADDRESS=C               LC_TELEPHONE=C            
## [11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       
## 
## attached base packages:
## [1] stats     graphics  grDevices utils     datasets  methods   base     
## 
## other attached packages:
## [1] gdata_2.13.3      ggplot2_1.0.0     microbiome_0.99.0 reshape_0.8.5    
## [5] vegan_2.0-10      lattice_0.20-29   permute_0.8-3     e1071_1.6-4      
## [9] knitr_1.6        
## 
## loaded via a namespace (and not attached):
##  [1] acepack_1.3-3.3     class_7.3-11        cluster_1.15.3     
##  [4] codetools_0.2-9     colorspace_1.2-4    df2json_0.0.2      
##  [7] digest_0.6.4        doParallel_1.0.8    dynamicTreeCut_1.62
## [10] evaluate_0.5.5      fastcluster_1.1.13  flashClust_1.01-2  
## [13] foreach_1.4.2       foreign_0.8-61      formatR_1.0        
## [16] Formula_1.1-2       grid_3.1.1          gtable_0.1.2       
## [19] gtools_3.4.1        Hmisc_3.14-5        igraph_0.7.1       
## [22] impute_1.38.1       iterators_1.0.7     labeling_0.3       
## [25] latticeExtra_0.6-26 MASS_7.3-34         matrixStats_0.10.0 
## [28] mixOmics_5.0-3      munsell_0.4.2       nnet_7.3-8         
## [31] parallel_3.1.1      pheatmap_0.7.7      plyr_1.8.1         
## [34] proto_0.3-10        RColorBrewer_1.0-5  Rcpp_0.11.2        
## [37] reshape2_1.4        RGCCA_2.0           rgl_0.94.1131      
## [40] rjson_0.2.14        R.methodsS3_1.6.1   rpart_4.1-8        
## [43] scales_0.2.4        splines_3.1.1       stringr_0.6.2      
## [46] survival_2.37-7     tools_3.1.1         WGCNA_1.41-1
```

