Carry out the following steps to install the microbiome R package. Note that admin rights may be required to complete the installation. Kindly report any problems to [developers](Contact).

  1. Install [R](http://www.r-project.org/) (NOTE: >=R-2.15.1 is
required! - readily available in WUR system)
  1. Consider installing [RStudio](http://rstudio.org); a high-quality graphical user interface to R
  1. If you use Windows, install
[RTools](http://cran.r-project.org/bin/windows/Rtools/) (version 215;
this is already installed in WUR R-2.15.1)
  1. Open R
  1. Install dependencies from the Tools panel, or with the following commands in R:
<pre><code>source("http://www.bioconductor.org/biocLite.R")
biocLite(c("affy", "limma", "preprocessCore", "qvalue", "RPA", "brew","DBI","fields","ggplot2","gplots","MASS","minet","mixOmics","netresponse","nlme","outliers","plyr","RColorBrewer","reshape2","R2HTML","svDialogs","vegan","WGCNA"))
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

