Installation instructions for the microbiome R package. Kindly report any problems for [admins](wiki/Contact).

1. Install [R](http://www.r-project.org/) (NOTE: >=R-2.15.0 is required!)

1. Install system dependencies (you may need admin rights for this):
   * Windows: [RTools](http://cran.r-project.org/bin/windows/Rtools/)
<!--
   * Windows: [PERL](http://www.perl.org/get.html) and [RTools](http://cran.r-project.org/bin/windows/Rtools/).
   * Mac: [XCode](http://developer.apple.com/xcode)
-->

1. In R, give the following installation commands:
   * install.packages("devtools")
   * library(devtools)
   * install_github(repo = "microbiome", username = "microbiome")

1. Test installation:
   * library("microbiome")

