### Clustering

[Hierarchical clustering](clustering)  
[Heatmaps](heatmap)  
[Interactive motionchart](motionchart)  
[Histograms, Clusters](LatentClassAnalysis)  


### Data projections

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes; see help(project.data) for details):  


```r
library(microbiome)
data.directory <- system.file("extdata", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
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
library(ggplot2)
theme_set(theme_bw(15))
ggplot(aes(x = Comp.1, y = Comp.2), data = proj) + geom_point()
```

![plot of chunk visu-example](figure/visu-example.png) 

```r

```

```r
# Plot the projection with sample names
ggplot(aes(x = Comp.1, y = Comp.2, label = rownames(proj)), data = proj) + geom_text()
```

![plot of chunk visu-example2](figure/visu-example2.png) 



### Plotting trends

Plot subject age versus phylotype abundance with smoothed confidence intervals:


```r
library(microbiome)
N <- 250
df <- data.frame(age = sort(runif(N, 0, 100)), hitchip = rnorm(N))
p <- vwReg(hitchip ~ age, df, shade = TRUE, mweight = TRUE, verbose = FALSE)
p <- p + xlab("Age (y)") + ylab("HITChip Signal")
print(p)
```

![plot of chunk visu-example3](figure/visu-example3.png) 



### Version information


```r
sessionInfo()
```

```
## R version 2.15.1 (2012-06-22)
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
##  [1] grid      splines   tcltk     parallel  stats     graphics  grDevices
##  [8] utils     datasets  methods   base     
## 
## other attached packages:
##  [1] netresponse_1.11.19 Rgraphviz_2.2.1     RColorBrewer_1.0-5 
##  [4] mclust_4.0          graph_1.36.1        dmt_0.8.10         
##  [7] Matrix_1.0-10       mvtnorm_0.9-9994    microbiome_0.3.66  
## [10] WGCNA_1.25-2        doParallel_1.0.1    iterators_1.0.6    
## [13] foreach_1.4.0       reshape_0.8.4       cluster_1.14.2     
## [16] Hmisc_3.10-1        survival_2.36-14    flashClust_1.01-2  
## [19] dynamicTreeCut_1.21 impute_1.32.0       vegan_2.0-5        
## [22] permute_0.7-0       svDialogs_0.9-52    svMisc_0.9-65      
## [25] svGUI_0.9-53        RPA_1.15.13         affydata_1.11.17   
## [28] affy_1.36.0         Biobase_2.18.0      BiocGenerics_0.4.0 
## [31] reshape2_1.2.2      qvalue_1.32.0       plyr_1.8           
## [34] multicore_0.1-7     mixOmics_4.0-2      pheatmap_0.7.4     
## [37] lattice_0.20-6      rgl_0.92.894        igraph0_0.5.6-2    
## [40] minet_3.12.0        infotheo_1.1.1      MASS_7.3-23        
## [43] ggplot2_0.9.3       knitr_0.9          
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   codetools_0.2-8      
##  [4] colorspace_1.2-0      dichromat_1.2-4       digest_0.6.0         
##  [7] evaluate_0.4.3        formatR_0.7           gtable_0.1.2         
## [10] labeling_0.1          munsell_0.4           preprocessCore_1.20.0
## [13] proto_0.3-10          scales_0.2.3          stats4_2.15.1        
## [16] stringr_0.6.2         tools_2.15.1          zlibbioc_1.4.0
```


