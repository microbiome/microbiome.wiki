# Reading the profiling results in R

The following examples show how to read preprocessed H/M/PitChip data from [run.profiling.script](profiling) output directory into R. 
The examples assume that you have produced the 'datadirectory' output directory on the shared MySQL database computer using 
[run.profiling.script](profiling). Copy this output directory on your own computer to carry out [further analysis](analysis).

<pre><code>\# L2 sum
level2.matrix <- read.profiling(level = "L2", method = "sum", data.dir = "datadirectory/")  
\# Oligo level data in original domain
oligo.matrix <- read.profiling(level = "oligo", data.dir = "datadirectory/")  
\# Oligo-phylogeny mappings
oligomap <- read.profiling(level = "oligomap", data.dir = "datadirectory/")
</pre></code>

