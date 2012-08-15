# Reading the profiling results in R

Assuming you have stored the output of the profiling script in
'datadirectory/' output directory, read the preprocessed data as follows. 
If you do not provide data directory, the GUI will ask for the file:


### Read preprocessed phylotype-level data (level2, rpa summarization)
<pre><code>
dat <- read.profiling("level2", "rpa", "datadirectory/") 
</pre></code>

### Oligo level data in original domain
<pre><code>
oligodata <- read.profiling("datadirectory/", "oligo") 
</pre></code>

### Oligo-phylogeny mappings
<pre><code>
phylogeny <- read.profiling("datadirectory/", "phylogeny")
</pre></code>
