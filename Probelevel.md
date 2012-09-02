Examples with simulated data. See [read.profiling](reading) to use your own data:


### Probe summarization

Summarize (preprocessed) oligo-level data into phylotype level; examples with simulated data; see [read.profiling](reading) for how to read data from your selected data directory.

<pre><code>library(microbiome)
data("toydata-hitchip") \# oligo.matrix.simulated
data("phylogeny")       \# phylogeny.info
dat <- summarize.probesets(phylogeny.info, log10(oligo.matrix.simulated), "sum", "species", verbose = TRUE, phylotype.rm.list("HITChip"))
</pre></code>


### Retrieve probe-level data

Get oligos for each probeset:

<pre><code>sets <- retrieve.probesets(phylogeny.info, level = "species", name = NULL)</pre></code>

Get probeset data matrix/matrices:

<pre><code>set <- get.probeset("Actinomyces naeslundii", "species", phylogeny.info, oligo.matrix.simulated, log10 = TRUE)</pre></code>
