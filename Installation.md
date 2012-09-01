Installation instructions for the microbiome R package. Kindly report any problems to [admins](Contact).

1. Install [R](http://www.r-project.org/) (NOTE: >=R-2.15.0 is required!)

1. Install system dependencies (you may need admin rights for this). If you use Windows, install [RTools](http://cran.r-project.org/bin/windows/Rtools/).

1. In R, give the following installation commands:
<pre><code>install.packages("devtools") \# Install the devtools package
library(devtools) \# Load devtools
install_github(repo = "microbiome", username = "microbiome") \# Install microbiome package
</pre></code>

1. Load microbiome package 
<pre><code>
library("microbiome")
</pre></code>

1. Try [examples with simulated data](documentation).
