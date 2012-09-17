Carry out the following steps to install the microbiome R package. Note that admin rights may be required to complete the installation. Kindly report any problems to [developers](Contact).

  1. Install [R](http://www.r-project.org/) (NOTE: >=R-2.15.1 is
required! - readily available in WUR system)
  1. Consider installing [RStudio](http://rstudio.org); a high-quality graphical user interface to R
  1. If you use Windows, install
[RTools](http://cran.r-project.org/bin/windows/Rtools/) (version 215;
this is already installed in WUR R-2.15.1 version)
  1. Open R
  1. Install Bioconductor dependencies from the Tools panel, or with the following commands in R:
<pre><code>source("http://www.bioconductor.org/biocLite.R")
biocLite(c("affy", "limma", "preprocessCore", "qvalue", "RPA", "NMF"))  
</pre></code>
  1. Install NMF package manually:
Download [NMF](http://cran.r-project.org/src/contrib/Archive/NMF/NMF_0.5.06.tar.gz). Then run the installation command for the downloaded file (tested in Linux and Mac; kindly report any Windows issues):
<pre><code>install.packages("NMF_0.5.06.tar.gz", repos = NULL, type = "source")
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
  1. If step 7 fails, you can still try manual installation: download [zipfile](https://github.com/microbiome/microbiome/zipball/master), extract the archive and use 
<pre><code>install.packages("path.to.package.archive/", type = "source", repos = NULL)</pre></code>
  1. If the step 8 fails due to missing dependencies, install the dependencies manually, then return to step 8.
  1. Test installation by loading the microbiome package in R
<pre><code>library("microbiome")</pre></code>
  1. Try out [examples with simulated data](analysis)

