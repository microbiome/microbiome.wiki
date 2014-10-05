### Clustering

[Density](density)  
[Hierarchical clustering](clustering)  
[Heatmaps](heatmap)  
[Interactive motionchart](motionchart)  
[Histograms, Clusters](LatentClassAnalysis)  


### Data projections

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes; see help(project.data) for details):  


```r
library(microbiome, quietly = TRUE)
data.directory <- system.file("extdata", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
			              data.dir = data.directory, log10 = TRUE)

# Note: transpose the data matrix into samples x features
proj <- project.data(t(genus.matrix.log10.simulated), type = "MDS.nonmetric")
```

```
## initial  value 15.632295 
## iter   5 value 12.895757
## iter  10 value 11.421017
## iter  15 value 11.072375
## iter  15 value 11.064577
## iter  20 value 10.139051
## iter  25 value 9.781502
## final  value 9.705087 
## converged
```

```r
# Plot the projection
library(ggplot2); 
theme_set(theme_bw(15))
ggplot(aes(x = Comp.1, y = Comp.2), data = proj) + geom_point()
```

![plot of chunk visu-example](figure/visu-example.png) 

Plot the projection with sample names:


```r
ggplot(aes(x = Comp.1, y = Comp.2, label = rownames(proj)), data = proj) + geom_text()
```

![plot of chunk visu-example2](figure/visu-example2.png) 


### Plotting trends

Plot subject age versus phylotype abundance with smoothed confidence intervals:


```r
library(microbiome)
N <- 250
df <- data.frame(age = sort(runif(N, 0, 100)), hitchip = rnorm(N))
p <- vwReg(hitchip~age, df, shade = TRUE, mweight = TRUE, verbose = FALSE)
p <- p + xlab("Age (y)") + ylab("HITChip Signal") 
print(p)
```

![plot of chunk visu-example3](figure/visu-example3.png) 

### Visualization utilities

* theme_bottom_border: ggplot2 theme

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
<<<<<<< HEAD
## [1] stats     graphics  grDevices utils     datasets  methods   base     
## 
## other attached packages:
## [1] ggplot2_1.0.0     microbiome_0.99.0 reshape_0.8.5     vegan_2.0-10     
## [5] lattice_0.20-29   permute_0.8-3     e1071_1.6-4       knitr_1.6        
## 
## loaded via a namespace (and not attached):
##  [1] acepack_1.3-3.3     class_7.3-11        cluster_1.15.3     
##  [4] codetools_0.2-9     colorspace_1.2-4    df2json_0.0.2      
##  [7] digest_0.6.4        doParallel_1.0.8    dynamicTreeCut_1.62
## [10] evaluate_0.5.5      fastcluster_1.1.13  flashClust_1.01-2  
## [13] foreach_1.4.2       foreign_0.8-61      formatR_1.0        
## [16] Formula_1.1-2       grid_3.1.1          gtable_0.1.2       
## [19] Hmisc_3.14-5        igraph_0.7.1        impute_1.38.1      
## [22] iterators_1.0.7     labeling_0.3        latticeExtra_0.6-26
## [25] MASS_7.3-34         matrixStats_0.10.0  mixOmics_5.0-3     
## [28] munsell_0.4.2       nnet_7.3-8          parallel_3.1.1     
## [31] pheatmap_0.7.7      plyr_1.8.1          proto_0.3-10       
## [34] RColorBrewer_1.0-5  Rcpp_0.11.2         reshape2_1.4       
## [37] RGCCA_2.0           rgl_0.94.1131       rjson_0.2.14       
## [40] R.methodsS3_1.6.1   rpart_4.1-8         scales_0.2.4       
## [43] splines_3.1.1       stringr_0.6.2       survival_2.37-7    
## [46] tools_3.1.1         WGCNA_1.41-1
=======
## [1] grid      parallel  stats     graphics  grDevices utils     datasets 
## [8] methods   base     
## 
## other attached packages:
##  [1] limma_3.20.9       gdata_2.13.3       googleVis_0.5.5   
##  [4] netresponse_1.16.0 Rgraphviz_2.8.1    RColorBrewer_1.0-5
##  [7] qvalue_1.38.0      minet_3.20.1       mclust_4.4        
## [10] graph_1.42.0       infotheo_1.2.0     igraph_0.7.1      
## [13] dmt_0.8.20         MASS_7.3-34        mvtnorm_1.0-0     
## [16] ggplot2_1.0.0      microbiome_0.99.2  reshape_0.8.5     
## [19] vegan_2.0-10       lattice_0.20-29    permute_0.8-3     
## [22] e1071_1.6-4        knitr_1.6         
## 
## loaded via a namespace (and not attached):
##  [1] acepack_1.3-3.3     BiocGenerics_0.10.0 class_7.3-11       
##  [4] cluster_1.15.3      codetools_0.2-9     colorspace_1.2-4   
##  [7] df2json_0.0.2       digest_0.6.4        doParallel_1.0.8   
## [10] dynamicTreeCut_1.62 evaluate_0.5.5      fastcluster_1.1.13 
## [13] flashClust_1.01-2   foreach_1.4.2       foreign_0.8-61     
## [16] formatR_1.0         Formula_1.1-2       gtable_0.1.2       
## [19] gtools_3.4.1        Hmisc_3.14-5        impute_1.38.1      
## [22] iterators_1.0.7     labeling_0.3        latticeExtra_0.6-26
## [25] Matrix_1.1-4        matrixStats_0.10.0  mixOmics_5.0-3     
## [28] munsell_0.4.2       nnet_7.3-8          pheatmap_0.7.7     
## [31] plyr_1.8.1          proto_0.3-10        Rcpp_0.11.2        
## [34] reshape2_1.4        RGCCA_2.0           rgl_0.94.1131      
## [37] rjson_0.2.14        RJSONIO_1.3-0       R.methodsS3_1.6.1  
## [40] rpart_4.1-8         scales_0.2.4        splines_3.1.1      
## [43] stats4_3.1.1        stringr_0.6.2       survival_2.37-7    
## [46] tcltk_3.1.1         tools_3.1.1         WGCNA_1.41-1
>>>>>>> 19a59384b85504870f957ca3ff3e9be41803e8fc
```

