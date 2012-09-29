### Calculate diversity indices

Alternative ways to estimate diversity, richness, and evenness for the samples (NOTE: oligo.matrix must be in absolute scale, not log10!). Examples with simulated data. See [read.profiling](reading) to use your own data files:

<pre><code>library(microbiome)
data("toydata-hitchip")  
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

<pre><code>library(microbiome)
data("toydata-hitchip")  
\# NOTE: use absolute-scale data for diversity calculations (no logarithm!)
my.data <- oligo.matrix.nolog.simulated  
\# Define sample groups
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


### Estimating relative abundancies

<pre><code>library(microbiome)
data("toydata-hitchip")  
\# NOTE: estimate relative abundancies for phylotypes based on  absolute-scale data for diversity calculations (no logarithm!)
my.data <- oligo.matrix.nolog.simulated  
rel <- relative.abundancies(my.data, det.th = NULL)
</pre></code>


### Abundance table

Calculate abundancies: discretize matrix to form abundancy table of form j, nj where j is number of counts and nj is number of phylotypes with the corresponding counts. This format is often required by richness estimation:

<pre><code>abu <- make.abundancy.table(log10(oligo.matrix.nolog.simulated), det.th = 0, discretization.resolution = 1)
</pre></code>


