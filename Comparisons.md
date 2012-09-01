Examples on comparing two sample groups based on simulated data. 
See [read.profiling](reading) to use your own data files:


# Wilcoxon test

### Graphical user interface 

Compare two sample groups and return adjusted p-values for each phylotype. This test uses unpaired Wilcoxon test with BH correction. For more options, see the command line version below.

<pre><code>library(microbiome)
data("toydata-hitchip")
pval <- check.wilcoxon(species.matrix, p.adjust.method = "BH")
pval <- check.wilcoxon(file = NULL, p.adjust.method = "BH")
</pre></code>


### Command line version

More flexibility with further options for two-group comparisons are available through command line. 

<pre><code>\# Specify the groups (for paired test: check that the paired values are in the same order in both groups)
group1 <- colnames(species.matrix)[1:3] 
group2 <- colnames(species.matrix)[4:6]  
\# Run Wilcoxon test for each phylotype (paired: TRUE/FALSE)
pval <- apply(species.matrix, 1, function (x) {wilcox.test(x[group1], x[group2], paired = FALSE)$p.value})  
\# Get false discovery rates (FDR); see help(p.adjust) for further options; defaults to Benjamini-Hochberg fdr
pval.adj <- p.adjust(pval, method = "fdr")  
\# Sort phylotypes by p-values
o <- order(pval)  
\# Arrange ordered results into table 
tab <- cbind(p.value = pval[o], FDR = pval.adj[o]) 
</pre></code>



   


