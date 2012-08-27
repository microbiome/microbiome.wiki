### Diversity analyses

Estimate diversity, richness, and evenness for the samples:

<pre><code>
library(microbiome)
data("toydata-hitchip")
# oligo.matrix <- read.profiling("oligo", data.dir = "datadirectory/")
div <- estimate.diversity(oligo.matrix, diversity.index = "shannon", det.th = NULL)
</pre></code>


Calculate abundancies: discretize Hitchip matrix to form abundancy table of form j, nj where j is number of counts and nj is number of phylotypes with the corresponding counts this format is often required by richness estimation

<pre><code>
abu <- make.abundancy.table(log10(oligo.matrix), det.th = 0, discretization.resolution = 1)
</pre></code>
