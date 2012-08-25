## Probe summarization

Summarize the (preprocessed) oligo-level data into phylotype level; 
toydata example:  

<pre><code>
library(microbiome)
data("toydata-hitchip")
phylogeny <- read.profiling("datadirectory/", "phylogeny")
species.matrix <- summarize.probesets(phylogeny, oligo.matrix, "sum", "species", verbose = TRUE, phylotype.rm.list("HITChip"))
</pre></code>

