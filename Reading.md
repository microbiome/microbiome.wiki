# Reading the profiling results in R

Read preprocessed H/M/PitChip data from 'run.profiling.script':

### Read preprocessed phylotype-level data (L2, sum)

Read [run.profiling.script](profiling) output into R

<pre><code>
level2.matrix <- read.profiling(level = "L2", method = "sum", data.dir = "datadirectory/") 
</pre></code>

### Oligo level data in original domain
<pre><code>
oligo.matrix <- read.profiling(level = "oligo", data.dir = "datadirectory/")
</pre></code>

### Oligo-phylogeny mappings
<pre><code>
oligomap <- read.profiling(level = "oligomap", data.dir = "datadirectory/")
</pre></code>
