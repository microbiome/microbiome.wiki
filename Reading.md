# Reading the profiling results in R

The following examples show how to read preprocessed H/M/PitChip data
from [run.profiling.script](profiling) output directory into R.  The
examples assume that you have produced the
'profiling.output.directory' output directory on the shared MySQL
database computer using [run.profiling.script](profiling). Copy this
output directory on your own computer to carry out [further
analysis](analysis). The examples below demonstrate how to read
preprocessed data from the data directory.

Pay attention to logarithmized data. Some methods require data in the
original scale, some in log10 domain. Erroneous choices can lead to
misleading interpretations. The appropriate function help pages help
with the correct choices.

<pre><code>\# Load the package
library(microbiome)  
\# Read your desired data file using the GUI
genus.matrix.log10 <- read.profiling(log10 = TRUE)  
\# Same but specify the data on command line:
genus.matrix.log10 <- read.profiling(level = "L2", method = "nmf", data.dir = "profiling.output.directory/", log10 = TRUE)  
\# Oligo level data in original domain: specifying the data directory on command line
oligo.matrix.nolog <- read.profiling(level = "oligo", data.dir = "profiling.output.directory/", log10 = FALSE)  
\# Oligo-phylogeny mapping table
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = "profiling.output.directory/")
</pre></code>


## Reading data from the old profiling script versions

<pre><code>\# Load the package
library(microbiome)  
\# Read L2 sum in log10
L2.log10 <- read.profiling(level = "L2", method = "sum", data.dir = "profiling.output.directory/", log10 = TRUE)  
\# Read species ave in log10
L2.log10 <- read.profiling(level = "species", method = "ave", data.dir = "profiling.output.directory/", log10 = TRUE)  
\# Oligo level data in original domain
oligo.nolog <- read.profiling(level = "oligo", data.dir = "profiling.output.directory/", log10 = FALSE)  
</pre></code>
