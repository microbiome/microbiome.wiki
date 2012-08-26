## Probe summarization

Summarize the (preprocessed) oligo-level data into phylotype level; 
example with simulated data:  

<pre><code>
library(microbiome)
data("toydata-hitchip")
phylogeny <- read.profiling("datadirectory/", "phylogeny")
dat <- summarize.probesets(phylogeny, log10(oligo.matrix), "sum", "species", verbose = TRUE, phylotype.rm.list("HITChip"))
</pre></code>

