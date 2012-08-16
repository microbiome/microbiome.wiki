# Data preprocessing and I/O

[Preprocessing data from MySQL database](profiling)
[Reading preprocessed data](reading)
[Visualization](visualization)
[Preprocessing HITChip atlas collection](atlas)
[Miscellaneous preprocessing functions](preprocessing-misc)

# Analysis 



### Stability analysis

Give input data 'dat' as phylotypes vs. samples matrix and calculate
stability as average Pearson correlation between the samples:

<pre><code>
library(microbiome)
data("toydata-hitchip")
stability <- calculate.stability(species.matrix)$stability
</pre></code>


### Diversity analysis

Estimate diversity, richness, and evenness for the samples:

<pre><code>
div <- estimate.diversity(read.profiling("oligo"), diversity.index = "shannon", det.th = NULL)
</pre></code>

Calculate and plot diversity indices:

<pre><code>
div <- PlotDiversity(read.profiling("oligo"), "shannon")
</pre></code>

Calculate abundancies:

* make.abundancy.table


### Phylogeny

Enrichment of higher phylogenetic levels among given phylotype list:

* Phylogeneticenrichments


Calculate HITChip phylogenetic tree for a given level using (assuming you have the required data files):

<pre><code>
f.phylomap  <- "HCphylogeny.tab.gz"
f.phylodist <- "HITChip.dismat.gz"
pd <- hitchip.phylodistance("level 2", f.phylomap, f.phylodist)
</pre></code>


### Distance matrices

Calculate distance matrix between input matrix columns:

<pre><code>
library(microbiome)
data("toydata-hitchip")
d <- distance.matrix(genus.matrix, method = "pearson")
</pre></code>


### Correlation analysis

Cross-correlate input variables between two data sets (samples x features matrices; matched samples assumed; correlations calculated between features):

<pre><code>
library(microbiome)
data("toydata-hitchip")
cc <- cross.correlate(metadata.df, t(genus.matrix))
</pre></code>









* [Utilities](utilities)
* [Visualization](visualization)
* [Experimental code](experimental)
* [Core microbiota](core)

