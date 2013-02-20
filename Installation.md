The microbiome R package provides tools for the analysis of 
HITChip, PITChip and MITChip microbiota profiling data. 

Carry out the following steps to install the microbiome R package. Note that admin rights may be required to complete the installation. Kindly report any problems to [developers](Contact).




To get started, you need to complete the following steps:
 1. [Join the microbiome-devel@googlegroups.com email list](contact)
 1. [Install the package](installation)
 1. [Extract and preprocess data from the MySQL database on the database computer](profiling)
 1. [Install the R package on your own computer](installation)
 1. [Read preprocessed data to your own computer](reading)
 1. [Analyse the data](analysis)





  1. Install [R](http://www.r-project.org/) (NOTE: >=R-2.15.1 is
required!)
  1. Consider installing [RStudio](http://rstudio.org); a high-quality graphical user interface to R
  1. If you use Windows, install
[RTools](http://cran.r-project.org/bin/windows/Rtools/) (version 216 for R-2.15.2, or version 215 for R-2.15.1; the latter is already installed in WUR)
  1. Open R
  1. Install dependencies from the Tools panel, or with the following commands in R:
<pre><code>source("http://www.bioconductor.org/biocLite.R")
biocLite(c("rgl", "ggplot2","MASS","methods","minet","mixOmics","plyr","qvalue","reshape2","RPA","svDialogs","vegan","WGCNA"))
</pre></code>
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


