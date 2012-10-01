### Probe summarization

Summarize (preprocessed) oligo-level data into phylotype level; examples with simulated data; see [read.profiling](reading) to use your own data.

<pre><code>library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
\# Read oligo-level data (here: simulated example data)
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, log10 = FALSE)  			     
\# Read phylogeny map
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)
\# Summarize oligos into higher level phylotypes
dat <- summarize.probesets(phylogeny.info, log10(oligo.matrix.nolog.simulated), "sum", "species", verbose = TRUE, phylotype.rm.list("HITChip"))
</pre></code>


### Retrieve probe-level data

Get oligos for each probeset:

<pre><code>sets <- retrieve.probesets(phylogeny.info, level = "species", name = NULL)</pre></code>

Get probeset data matrix/matrices:

<pre><code>set <- get.probeset("Actinomyces naeslundii", "species", phylogeny.info, oligo.matrix.nolog.simulated, log10 = TRUE)</pre></code>
