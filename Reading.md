# Reading the profiling results in R

Read preprocessed H/M/PitChip data from 'run.profiling.script':

### Read preprocessed phylotype-level data (level2, sum)
<pre><code>
dat <- read.profiling("level2", "sum", data.dir = "datadirectory/") 
</pre></code>

### Oligo level data in original domain
<pre><code>
oligodata <- read.profiling("oligo", data.dir = "datadirectory/")
</pre></code>

### Oligo-phylogeny mappings
<pre><code>
phylogeny <- read.profiling("phylogeny", data.dir = "datadirectory/")
</pre></code>
