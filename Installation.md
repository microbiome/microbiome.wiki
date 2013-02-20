Carry out the following steps to install the R package/s. Note that
admin rights may be required to complete the installation. Kindly
report any problems to [developers](Contact).

## Install R

  1. Install [R](http://www.r-project.org/) (NOTE: >=R-2.15.1 is required!)
  1. Consider installing [RStudio](http://rstudio.org); a high-quality graphical user interface to R
  1. If you use Windows, install also [RTools](http://cran.r-project.org/bin/windows/Rtools/) (version 216 for R-2.15.2, or version 215 for R-2.15.1; if not already in your system; WUR currently has 215)

## Install dependent packages
  1. Open R
  1. Install dependencies from the Tools panel, or by running the following commands in R:


```{r installation, message=FALSE, warning=FALSE}
source("http://www.bioconductor.org/biocLite.R")
biocLite(c("affy", "DBI", "ggplot2","MASS","methods","minet","mixOmics","plyr","qvalue","reshape2","RPA","svDialogs","vegan","WGCNA", "preprocessCore", "RMySQL", "tcltk", "ggplot2", "qvalue"))
```



## Install microbiome package

## Install HITChipDB package





  1. If some of these installations fail, ensure from the tools panel that you have access to CRAN, Bioconductor and RForge repositories, then return to previous step. 
  1. Install microbiome package from GitHub by giving the following installation commands in R:
<pre><code>\# Install the devtools package
install.packages("devtools")  
\# Load the devtools package
library(devtools)  
\# Install the microbiome package
install_github(repo = "microbiome", username = "microbiome")
</pre></code>
  1. Test installation by loading the microbiome package in R
<pre><code>library("microbiome")</pre></code>
  1. Try out [examples with simulated data](analysis)


