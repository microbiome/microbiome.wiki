### Calculate diversity indices

Estimate diversity, richness, and evenness for the samples (NOTE: oligo.matrix must be in absolute scale, not log10!). Examples with simulated data. See [read.profiling](reading) to use your own data files:

<pre><code>library(microbiome)
data("toydata-hitchip")
diversity.table <- estimate.diversity(oligo.matrix.nolog.simulated, diversity.index = "shannon", det.th = NULL)
</pre></code>

Write diversity table into file:

<pre><code>output.dir <- "./"
write.table(diversity.table, file = paste(output.dir, "/DiversityTable.tab", sep=""), sep = "\t")
</pre></code>


### Diversity boxplot

Produce diversity boxplot for your selected sample groups (NOTE: colors and sample groups are specified before function call):

<pre><code>library(microbiome)
data("toydata-hitchip")
\# Define sample groups
\# Alternatively, read metadata from file. See
\# https://github.com/microbiome/microbiome/wiki/reading for details
\# sample.groups <- metadata.simulated$group
sample.groups <- list(Group1 = rownames(diversity.table)[1:3], 
	      	      Group2 = rownames(diversity.table)[4:6])
\# Define colors for each sample group
col.list <- gray(seq(0, 1, length = length(sample.groups))
names(col.list) <- names(sample.groups)
\# Plot diversity boxplots
sample.groups <- diversity.boxplot(diversity.table, diversity.index = "invsimpson",
	      	 	col.list = col.list, sample.groups = sample.groups)
</pre></code>

Save image into PDF file:

<pre><code>output.dir <- "./"
pdf(paste(output.dir, "/diversityboxplot.pdf", sep=""))
sample.groups <- diversity.boxplot(diversity.table, diversity.index = "invsimpson", 
	      	 col.list = col.list, sample.groups = sample.groups)
dev.off()
</pre></code>

### Abundancy table

Calculate abundancies: discretize matrix to form abundancy table of form j, nj where j is number of counts and nj is number of phylotypes with the corresponding counts. This format is often required by richness estimation:

<pre><code>abu <- make.abundancy.table(log10(oligo.matrix.nolog.simulated), det.th = 0, discretization.resolution = 1)
</pre></code>


