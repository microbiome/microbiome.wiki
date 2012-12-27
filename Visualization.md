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
##  [1] splines   tcltk     parallel  grid      stats     graphics  grDevices
##  [8] utils     datasets  methods   base     
## 
## other attached packages:
##  [1] googleVis_0.3.0       RJSONIO_1.0-1         microbiome_0.3.59    
##  [4] WGCNA_1.23-1          cluster_1.14.3        Hmisc_3.10-1         
##  [7] survival_2.36-14      flashClust_1.01-2     dynamicTreeCut_1.21  
## [10] impute_1.32.0         vegan_2.0-5           permute_0.7-0        
## [13] svDialogs_0.9-52      svMisc_0.9-65         svGUI_0.9-53         
## [16] RPA_1.15.11           affydata_1.11.17      R2HTML_2.2           
## [19] reshape2_1.2.1        preprocessCore_1.20.0 outliers_0.14        
## [22] nlme_3.1-105          netresponse_1.11.11   Rgraphviz_2.2.1      
## [25] reshape_0.8.4         plyr_1.7.1            RColorBrewer_1.0-5   
## [28] qvalue_1.32.0         mclust_4.0            graph_1.36.0         
## [31] dmt_0.8.10            Matrix_1.0-10         mvtnorm_0.9-9993     
## [34] mixOmics_4.0-2        pheatmap_0.7.3        lattice_0.20-10      
## [37] rgl_0.92.894          igraph0_0.5.5-3       minet_3.12.0         
## [40] infotheo_1.1.0        limma_3.14.1          gplots_2.11.0        
## [43] MASS_7.3-22           KernSmooth_2.23-8     caTools_1.13         
## [46] bitops_1.0-4.1        gdata_2.12.0          gtools_2.7.0         
## [49] fields_6.7            spam_0.29-2           DBI_0.2-5            
## [52] brew_1.0-6            affy_1.36.0           Biobase_2.18.0       
## [55] BiocGenerics_0.4.0    ggplot2_0.9.2.1       knitr_0.8            
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0       BiocInstaller_1.8.3 colorspace_1.2-0   
##  [4] dichromat_1.2-4     digest_0.5.2        evaluate_0.4.2     
##  [7] formatR_0.6         gtable_0.1.1        labeling_0.1       
## [10] memoise_0.1         munsell_0.4         proto_0.3-9.2      
## [13] scales_0.2.2        stats4_2.15.2       stringr_0.6.1      
## [16] tools_2.15.2        zlibbioc_1.4.0
```


