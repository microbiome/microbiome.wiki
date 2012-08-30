# Comparisons

Compare two groups of samples with Wilcoxon test (unpaired; BH correction) through graphical user interface:

<pre><code>
library(microbiome)
data("toydata-hitchip")
pval <- check.wilcoxon(species.matrix, p.adjust.method = "BH")
pval <- check.wilcoxon(file = NULL, p.adjust.method = "BH")
</pre></code>