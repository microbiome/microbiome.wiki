### Matrix visualization

Matrix heatmaps:


```r
library(microbiome)
```

```
## Loading required package: e1071
## Loading required package: vegan
## Loading required package: permute
## Loading required package: lattice
## This is vegan 2.0-10
## Loading required package: reshape
## 
## microbiome R package (microbiome.github.com)
##           
## 
## 
##  Copyright (C) 2011-2014 
##           Leo Lahti and Jarkko Salojarvi 
## 
##         
##           <microbiome-admin@googlegroups.com>
## 
## 
## Attaching package: 'microbiome'
## 
## The following object is masked from 'package:vegan':
## 
##     diversity
## 
## The following object is masked from 'package:lattice':
## 
##     densityplot
## 
## The following object is masked from 'package:e1071':
## 
##     impute
```

```r
data.directory <- system.file("extdata", package = "microbiome")

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
			              data.dir = data.directory, log10 = TRUE)  
```

```
<<<<<<< HEAD
## Reading /home/lei/R/x86_64-pc-linux-gnu-library/3.1/microbiome/extdata/L2-frpa.tab
=======
## Reading /home/antagomir/R/x86_64-pc-linux-gnu-library/3.1/microbiome/extdata/L2-frpa.tab
>>>>>>> 19a59384b85504870f957ca3ff3e9be41803e8fc
## Logarithmizing the data
```

```r
tmp <- PlotMatrix(genus.matrix.log10.simulated, type = "twoway")
```

![plot of chunk matvisu-example](figure/matvisu-example.png) 


Project high-dimensional data on two-dimensional plane by various methods 
including PCA, MDS, Sammons mapping etc. (for visualization purposes):

* project.data

