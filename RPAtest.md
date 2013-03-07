# Robust Probabilistic Averaging (RPA)

[Robust Probabilistic Averaging (RPA)](http://bioconductor.org/packages/release/bioc/html/RPA.html) is a fully scalable, general-purpose algorithm that can be used to
preprocess short oligonucleotide gene expression microarray
collections of any size, from moderately sized standard data sets to
large microarray atlases involving tens of thousands of samples. In
addition, RPA provides explicit data-driven estimates of
probe-specific affinity and noise based on a rigorous probabilistic
model.


### Comparison to alternative methods

RPA outperforms the standard RMA algorithm on moderately sized
standard data sets ([Lahti et
al. 2011](http://www.computer.org/csdl/trans/tb/2011/01/ttb2011010217-abs.html);
[Lahti et al. 2012](http://arxiv.org/abs/1212.5932)).  RPA is the only
fully scalable preprocessing algorithm that is applicable to all short
oligonucleotide platforms; the another alternative, fRMA, is only
applicable to few Affymetrix platforms.

### Installing RPA

To install RPA, run the following in R:


```r
source("http://www.bioconductor.org/biocLite.R")
biocLite("RPA")
library(RPA)
```



### Fully scalable preprocessing for short oligonucleotide microarray atlases (Affymetrix gene expression and other)

To preprocess large CEL file collections, use:


```r

# Load the package
library(RPA)

# List CEL files:
cel.files <- sample(list.celfiles("cel.path", full.names = TRUE), 50)
```

```
## Error: invalid first argument
```

```r

# Online-RPA
res <- rpa.online(cel.files = cel.files, save.batches.dir = ".")
```

```
## Error: object 'cel.files' not found
```

```r

# Regular RPA
res2 <- rpa(cel.files = cel.files)
```

```
## Error: object 'cel.files' not found
```

```r

# Compare regular and online versions of RPA with randomly selected data
# subset
rs <- sample(length(as.vector(exprs(res$expressionSet))), 1000)
```

```
## Error: error in evaluating the argument 'x' in selecting a method for
## function 'sample': Error in exprs(res$expressionSet) : error in evaluating
## the argument 'object' in selecting a method for function 'exprs': Error:
## object 'res' not found
```

```r
plot(cbind(RPA.online = as.vector(exprs(res$expressionSet))[rs], RPA.regular = as.vector(exprs(res2))[rs]), 
    main = "Online-RPA vs. Regular-RPA")
```

```
## Error: error in evaluating the argument 'object' in selecting a method for
## function 'exprs': Error: object 'res' not found
```

```r
abline(0, 1)
```

```
## Error: plot.new has not been called yet
```


Note that intermediate results are saved to temporary files to speed
up processing. The implementation has been tested in Linux/Mac.


### Standard Affymetrix preprocessing

RPA can be used for standard preprocessing of Affymetrix and other sources of short oligonucleotide array data. Standard support for alternative CDF environments is provided. The output is a standard ExpressionSet object which allows downstream analysis with standard R/BioC tools. The following example illustrates rpa with the Dilution example affybatch. Alternatively, you can provide a list of CEL files: 


```r
# Load RPA
library(RPA)

# Load example data (Dilution affybatch)
require(affy)
require(affydata)
data(Dilution)

# Preprocess the example affybatch
eset <- rpa(Dilution)
```



### Probe performance analytics

Get estimates of probe-specific affinity and variance:


```r
# Fit RPA
rpa.results <- rpa.complete(Dilution)

# Get preprocessed expressionSet
eset <- rpa.results$eset

# List probe parameters
probe.parameters.table <- probetable(rpa.results$probe.parameters)

# Investigate probe parameters
head(probe.parameters.table)
```

```
##   probeset probe.index   tau2 affinity quantile.basis
## 1  1000_at           1 0.7406  0.24407          1.675
## 2  1000_at           2 0.6719 -0.01055          1.715
## 3  1000_at           3 0.6806 -2.37639          1.735
## 4  1000_at           4 0.6788  1.43692          1.742
## 5  1000_at           5 0.7445 -2.07684          1.749
## 6  1000_at           6 0.6773  1.35097          1.751
```

```r

# Visualize the probeset and probe effects
tmp <- rpa.plot(rpa.results, set = "1000_at")
```

![plot of chunk pa-noise](figure/pa-noise.png) 


### General usage and validation with toy data

To preprocess othe§r sources of short oligonucleotide array data or
analogous multi-sensor observations, use the general function rpa.fit


```r
toydata <- sample.probeset(P = 10, n = 50, shape = 1, scale = 1, mu.real = 2)
fitted <- rpa.fit(toydata$dat)

par(mfrow = c(3, 1))
barplot(rbind(Real = toydata$affinity, Estimated = fitted$affinity), main = "Affinity (over probes)", 
    beside = T, legend = T)
barplot(rbind(Real = toydata$tau2, Estimated = fitted$tau2), main = "Variance (over probes)", 
    beside = T, legend = T)
barplot(rbind(Real = toydata$mu, Estimated = fitted$mu), main = "Probeset signal (over samples)", 
    beside = T, legend = T)
```

![plot of chunk pa-iter](figure/pa-iter.png) 




### Technical details and citing RPA 

Please cite the following work:

**Probabilistic analysis of probe reliability in differential gene expression studies with short oligonucleotide arrays** Leo Lahti, Laura L. Elo, Tero Aittokallio, and Samuel Kaski. _IEEE/ACM Transactions on Computational Biology and Bioinformatics_ 8(1):217-25, 2011. {[abstract](http://www.computer.org/csdl/trans/tb/2011/01/ttb2011010217-abs.html) | [preprint pdf](http://www.roihu.info/publications/preprints/TCBB10.pdf) | [R/Bioconductor (RPA)](http://bioconductor.org/packages/release/bioc/html/RPA.html)}.

**Fully scalable online-preprocessing algorithm for short oligonucleotide microarray atlases** Leo Lahti, Aurora Torrente, Laura L Elo, Alvis Brazma, Johan Rung. In review. {[arXiv preprint](http://arxiv.org/abs/1212.5932) | [R/Bioconductor](http://www.bioconductor.org/packages/devel/bioc/html/RPA.html) | [Wiki examples](https://github.com/microbiome/microbiome/wiki/RPA)}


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
## [1] parallel  stats     graphics  grDevices utils     datasets  methods  
## [8] base     
## 
## other attached packages:
## [1] hgu95av2cdf_2.11.0   AnnotationDbi_1.20.3 RPA_1.15.35         
## [4] affydata_1.11.17     affy_1.36.1          Biobase_2.18.0      
## [7] BiocGenerics_0.4.0   knitr_1.1           
## 
## loaded via a namespace (and not attached):
##  [1] affyio_1.26.0         BiocInstaller_1.8.3   DBI_0.2-5            
##  [4] digest_0.6.3          evaluate_0.4.3        formatR_0.7          
##  [7] IRanges_1.16.5        preprocessCore_1.20.0 RSQLite_0.11.2       
## [10] stats4_2.15.3         stringr_0.6.2         tools_2.15.3         
## [13] zlibbioc_1.4.0
```



