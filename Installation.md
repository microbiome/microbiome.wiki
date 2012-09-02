Installation instructions for the microbiome R package. Kindly report any problems to [admins](Contact).

1. Install [R](http://www.r-project.org/) (NOTE: >=R-2.15.0 is required!)
1. Install microbiome package (you may need admin rights):
  * Windows: Download and install [zip file](https://github.com/microbiome/microbiome/zipball/master)
  * Mac/Linux: Download and install [tarball](https://github.com/microbiome/microbiome/tarball/master) using the install.packages command in R
1. If the step 2 fails, try the following:
  * In Windows, install [RTools](http://cran.r-project.org/bin/windows/Rtools/). In Mac/Linux, ignore this step.
  * In R, give the following installation commands:
<pre><code>install.packages("devtools") \# Install the devtools package
library(devtools) \# Load devtools
install_github(repo = "microbiome", username = "microbiome") \# Install microbiome package
</pre></code>

1. Load the microbiome package 
<pre><code>library("microbiome")</pre></code>

1. Try [examples with simulated data](documentation).
