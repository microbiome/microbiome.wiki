### Distance matrices

Calculate dissimilarity matrix between input matrix columns. 
Examples with simulated data. See [read.profiling](reading) to use your own data files:


```r
library(microbiome, quietly = TRUE)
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

genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)

d <- distance.matrix(genus.matrix.log10.simulated, method = "spearman")
```



### Correlation analysis

Cross-correlate input variables between two data sets (samples x features matrices; matched samples assumed; correlations calculated between features). For instance, between phylotypes and environmental variables:


```r
# Determine sample size
N <- ncol(genus.matrix.log10.simulated)

# Create some random sample information for the metadata
metadata.simulated <- data.frame(list(sampleID = colnames(genus.matrix.log10.simulated), 
    subjectID = paste("subjectID", rep(1:4, 5)), group = sample(paste("group", 
        rep(1:4, 5))), time = paste("group", rep(1:4, 5)), age = runif(N, 0, 
        100), gender = sample(c("M", "F"), N, replace = TRUE), diet = sample(c("Apricots", 
        "Beverages", "Carrots"), N, replace = TRUE)))

# Calculate correlations between metadata and profiling data
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "table", 
    p.adj.method = "BH")

print(head(cc))
```

```
##     X1                                    X2 Correlation  p.adj
## 7  age                    Anaerobiospirillum     -0.6111 0.4971
## 69 age                           Haemophilus     -0.5776 0.4971
## 67 age                               Gemella     -0.5402 0.5316
## 55 age        Enterobacter aerogenes et rel.     -0.5026 0.5316
## 94 age Peptostreptococcus anaerobius et rel.     -0.5000 0.5316
## 44 age      Clostridium stercorarium et rel.      0.4720 0.5316
```




Matrix mode plus visualization for the similarity matrix:  


```r
cc <- cross.correlate(metadata.simulated, t(genus.matrix.log10.simulated), mode = "matrix")

tmp <- PlotMatrix(t(cc$cor), type = "twoway")
```

![plot of chunk metrics-example3](figure/metrics-example3.png) 

