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
##  [1] splines   grid      parallel  stats     graphics  grDevices utils    
##  [8] datasets  methods   base     
## 
## other attached packages:
##  [1] microbiome_0.3.77    WGCNA_1.25-2         doParallel_1.0.1    
##  [4] iterators_1.0.6      foreach_1.4.0        cluster_1.14.3      
##  [7] Hmisc_3.10-1         survival_2.37-2      flashClust_1.01-2   
## [10] dynamicTreeCut_1.21  impute_1.32.0        vegan_2.0-6         
## [13] permute_0.7-0        svDialogs_0.9-54     svGUI_0.9-54        
## [16] reshape2_1.2.2       mixOmics_4.1-3       pheatmap_0.7.4      
## [19] rgl_0.93.928         netresponse_1.10.0   Rgraphviz_2.2.1     
## [22] reshape_0.8.4        plyr_1.8             RColorBrewer_1.0-5  
## [25] qvalue_1.32.0        minet_3.12.0         infotheo_1.1.1      
## [28] mclust_4.0           graph_1.36.2         ggplot2_0.9.3       
## [31] igraph0_0.5.6-2      dmt_0.8.10           MASS_7.3-23         
## [34] Matrix_1.0-11        lattice_0.20-13      mvtnorm_0.9-9994    
## [37] hgu95av2cdf_2.11.0   AnnotationDbi_1.20.3 RPA_1.14.0          
## [40] affydata_1.11.17     affy_1.36.1          Biobase_2.18.0      
## [43] BiocGenerics_0.4.0   knitr_1.1           
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   codetools_0.2-8      
##  [4] colorspace_1.2-1      DBI_0.2-5             dichromat_2.0-0      
##  [7] digest_0.6.3          evaluate_0.4.3        formatR_0.7          
## [10] gtable_0.1.2          IRanges_1.16.5        labeling_0.1         
## [13] munsell_0.4           preprocessCore_1.20.0 proto_0.3-10         
## [16] RSQLite_0.11.2        scales_0.2.3          stats4_2.15.2        
## [19] stringr_0.6.2         tcltk_2.15.2          tools_2.15.2         
## [22] zlibbioc_1.4.0
```


