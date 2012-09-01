# Comparisons

## Graphical user interface version

Compare two sample groups and return adjusted p-values for each phylotype (unpaired Wilcoxon test; BH correction). The species.matrix is provided in the toydata; you can also [read it from file](reading):

<pre><code>
library(microbiome)
data("toydata-hitchip")
pval <- check.wilcoxon(species.matrix, p.adjust.method = "BH")
pval <- check.wilcoxon(file = NULL, p.adjust.method = "BH")
</pre></code>


## Command line version

More flexibility with further options for two-group comparisons are available through command line. 

<pre><code>
group1 <- colnames(species.matrix)[1:3] \# Specify
group2 <- colnames(species.matrix)[4:6] \# the groups
pval <- apply(species.matrix, 1, function (x) {wilcox.test(x[group1], x[group2], paired = FALSE)$p.value}) \# Run Wilcoxon test for each phylotype
pval.adj <- p.adjust(pval, method = "fdr") \# Get false discovery rates (FDR)
o <- order(pval) \# Sort phylotypes by p-values
tab <- cbind(p.value = pval[o], FDR = pval.adj[o]) \# Write results to table (with ordering)
</pre></code>


   


