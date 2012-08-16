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