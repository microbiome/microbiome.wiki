# Miscellaneous preprocessing functions

### Retrieving and preprocessing data from the MySQL database

[Preprocessing array data ('profiling script')](profiling)  
[Preprocessing HITChip atlas collection](atlas)  

### Miscellaneous

Summarize (preprocessed) oligo-level data into phylotype level; 
example with simulated data:  

<pre><code>
library(microbiome)
data("toydata-hitchip")
phylogeny <- read.profiling("datadirectory/", "phylogeny")
dat <- summarize.probesets(phylogeny, log10(oligo.matrix), "sum", "species", verbose = TRUE, phylotype.rm.list("HITChip"))
</pre></code>


Split data into training and test samples

<pre><code>
library(microbiome)
data("toydata-hitchip")
splitted.data <- pick.training.samples(metadata.df, training.fraction = 0.80, rseed = 1463)
</pre></code>

### Miscellaneous utility functions

<pre><code>
sets <- retrieve.probesets(phylogeny, level = "species", name = NULL)
</pre></code>

Get probeset data matrix/matrices:

<pre><code>
set <- get.probeset("Actinomyces naeslundii", "species", phylogeny, oligo.matrix, log10 = TRUE)
</pre></code>
