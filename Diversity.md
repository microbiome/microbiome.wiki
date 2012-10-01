### Calculate diversity indices

Alternative ways to estimate diversity, richness, and evenness for the samples (NOTE: oligo.matrix must be in absolute scale, not log10!). Examples with simulated data. See [read.profiling](reading) to use your own data files:

<pre><code>library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = profiling.output.directory, log10 = FALSE)  			    	
\# NOTE: use absolute-scale data for diversity calculations (no logarithm!)
my.data <- oligo.matrix.nolog.simulated  
\# This will return a samples x indices table with richness, evenness and diversity collected in one table
diversity.table <- estimate.diversity(my.data, diversity.index = "shannon", det.th = NULL)  
\# Estimate richness, evenness, and diversity separately
di <- diversity(my.data, diversity.index = "shannon")
ri <- richness(my.data, det.th = NULL)
ev <- evenness(my.data, det.th = NULL)
</pre></code>


### Diversity boxplot

Produce diversity boxplot for your selected sample groups (NOTE: colors and sample groups are specified before function call):

<pre><code>\# Define sample groups 
\# Alternatively, read metadata from file. See
\# https://github.com/microbiome/microbiome/wiki/reading for details
\# sample.groups <- metadata.simulated$group
sample.groups <- list(Group1 = colnames(my.data)[1:3], 
	      	      Group2 = colnames(my.data)[4:6])
\# Plot diversity boxplots
res <- diversity.boxplot(my.data, sample.groups, diversity.index = "shannon")  
\# The function also returns the sample groups and diversity values used for the plot
sample.groups <- res$sample.groups
diversity.table <- res$diversity.table 
</pre></code>

Saving image into PDF file:

<pre><code>output.dir <- "./"
pdf(paste(output.dir, "/diversityboxplot.pdf", sep=""))
res <- diversity.boxplot(my.data, sample.groups, diversity.index = "shannon")
diversity.table <- res$diversity.table 
dev.off()
</pre></code>

Writing diversity table into file:

<pre><code>output.dir <- "./"
write.table(diversity.table, file = paste(output.dir, "/DiversityTable.tab", sep=""), sep = "\t")
</pre></code>


### Phylotype-specific diversity tables

Retrieve phylotypes x samples table which presents diversity within each higher-level taxonomic category for each sample.

<pre><code>library(microbiome)
\# Read oligo-level data
data.directory <- system.file("extdata/", package = "microbiome")
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = profiling.output.directory, log10 = FALSE)  			    	
\# Read mappings between taxonomic levels
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)
\# Produce phylotypes vs. samples diversity table
divtab <- diversity.table(oligo.matrix.nolog.simulated, phylogeny.info, level.from = "L1", level.to = "oligo", diversity.index = "shannon") 
</pre></code>

### Estimating relative abundancies

<pre><code>\# NOTE: estimate relative abundancies for phylotypes based on  absolute-scale data for diversity calculations (no logarithm!)
rel <- relative.abundance(my.data, det.th = NULL)
</pre></code>


### Abundance table

Calculate abundancies: discretize matrix to form abundancy table of form j, nj where j is number of counts and nj is number of phylotypes with the corresponding counts. This format is often required by richness estimation:

<pre><code>abu <- make.abundancy.table(log10(oligo.matrix.nolog.simulated), det.th = 0, discretization.resolution = 1)
</pre></code>


