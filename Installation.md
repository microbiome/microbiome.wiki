Carry out the following steps to install the microbiome R package. Note that admin rights may be required to complete the installation. Kindly report any problems to [developers](Contact).

  1. Install [R](http://www.r-project.org/) (NOTE: >=R-2.15.1 is required!)
  1. Consider installing [RStudio](http://rstudio.org); a high-quality graphical user interface to R
  1. If you use Windows, install [RTools](http://cran.r-project.org/bin/windows/Rtools/) (version 215)
  1. Open R
  1. Install Bioconductor dependencies with the following commands in R:
<pre><code>source("http://www.bioconductor.org/biocLite.R")
biocLite(c("affy", "limma", "preprocessCore", "qvalue", "RPA"))  
</pre></code>
  1. If some of these installations fail, ensure from the tools panel that you have access to CRAN, Bioconductor and RForge repositories, then return to previous step.
  1. If pheatmap installation fails, download pheatmap [source file](http://cran.r-project.org/web/packages/pheatmap/index.html) (zip on Windows) and install it manually.
  1. Install microbiome package from GitHub by giving the following installation commands in R:
<pre><code>\# Install and load the devtools package
install.packages("devtools") 
library(devtools)  
\# Install the microbiome package
install_github(repo = "microbiome", username = "microbiome") \# Install microbiome package
</pre></code>
  1. If GitHub installation (above) fails, you can try manual installation: download [zipfile](https://github.com/microbiome/microbiome/zipball/master), extract the archive and use 
<pre><code>install.packages("path.to.package.archive/", type = "source", repos = NULL)</pre></code>
  1. Install manually the dependencies if required; then run the install.packages command again.
  1. Test installation by loading the microbiome package in R
<pre><code>library("microbiome")</pre></code>
  1. Try out [examples with simulated data](analysis)

