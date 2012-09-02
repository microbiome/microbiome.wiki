### Probe summarization

Summarize (preprocessed) oligo-level data into phylotype level; examples with simulated data:  

<pre><code>library(microbiome)
data("toydata-hitchip")
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = "datadirectory/")
dat <- summarize.probesets(phylogeny.info, log10(oligo.matrix), "sum", "species", verbose = TRUE, phylotype.rm.list("HITChip"))
</pre></code>


### Retrieve probe-level data

Get oligos for each probeset:

<pre><code>sets <- retrieve.probesets(phylogeny.info, level = "species", name = NULL)</pre></code>

Get probeset data matrix/matrices:

<pre><code>set <- get.probeset("Actinomyces naeslundii", "species", phylogeny.info, oligo.matrix, log10 = TRUE)</pre></code>
