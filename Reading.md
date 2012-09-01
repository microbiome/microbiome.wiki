# Reading the profiling results in R

Read preprocessed H/M/PitChip data from [run.profiling.script](profiling) output directory into R:

<pre><code>
\# L2 sum
level2.matrix <- read.profiling(level = "L2", method = "sum", data.dir = "datadirectory/") 

\# Oligo level data in original domain
oligo.matrix <- read.profiling(level = "oligo", data.dir = "datadirectory/")

\# Oligo-phylogeny mappings
oligomap <- read.profiling(level = "oligomap", data.dir = "datadirectory/")
</pre></code>

