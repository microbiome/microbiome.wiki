# Analysis functions


### Stability analysis

* calculate.stability: 

Give input data 'dat' as phylotypes vs. samples matrix and calculate
stability as average Pearson correlation between the samples:

<pre><code>
library(microbiome)
data("toydata-hitchip")
stability <- calculate.stability(species.matrix)$stability
</pre></code>


## Documentation coming soon:

* distance.matrix: correlation-based distance matrix

* pairwise.comparisons: pairwise comparison between factor levels

* check.wilcoxon: check.wilcoxon

* cross.correlate: Cross-correlate input variables

* estimate.diversity: Estimate diversities for each sample (column)

* make.abundancy.table: Calculate abundancies

* nmf.R, lm.R: JSa

* Phylogeneticenrichments: higher phylogenetic level enrichments

* calculate.hclust: Calculate hierarchical clustering for standard selections in profiling script

* project.data: Project high-dimensional data on two-dimensional plane by various methods




