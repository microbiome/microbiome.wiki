# Reading the profiling results in R

Read preprocessed H/M/PitChip data from 'run.profiling.script':

### Read preprocessed phylotype-level data (L2, sum)

* Read [run.profiling.script](profiling) output into R

<pre><code>
level2.matrix <- read.profiling("L2", "sum", data.dir = "datadirectory/") 
</pre></code>

### Oligo level data in original domain
<pre><code>
oligo.matrix <- read.profiling("oligo", data.dir = "datadirectory/")
</pre></code>

### Oligo-phylogeny mappings
<pre><code>
phylogeny <- read.profiling("phylogeny", data.dir = "datadirectory/")
</pre></code>
