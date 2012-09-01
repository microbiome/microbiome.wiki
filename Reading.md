# Reading the profiling results in R

The following examples show how to read preprocessed H/M/PitChip data from [run.profiling.script](profiling) output directory into R. The examples assume that you have produced the 'datadirectory' output directory on the shared MySQL database computer using [run.profiling.script](profiling). Copy the output directory on your own computer to carry out [further analysis](analysis).

<pre><code>\# Specify the data directory (produced by run.profiling.script)
my.data.directory <- "datadirectory/"
\#L2 sum matrix
level2.matrix <- read.profiling(level = "L2", method = "sum", data.dir = my.data.directory)  
\# Oligo level data in original domain
oligo.matrix <- read.profiling(level = "oligo", data.dir = my.data.directory)  
\# Oligo-phylogeny mappings
oligomap <- read.profiling(level = "oligomap", data.dir = my.data.directory)
</pre></code>

