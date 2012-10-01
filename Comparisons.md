# Wilcoxon test

Examples on comparing two sample groups based on simulated data. 
See [read.profiling](reading) to use your own data files:


### Graphical user interface 

Compare two sample groups and return adjusted p-values for each phylotype. This test uses unpaired Wilcoxon test with BH correction. For more options, see the command line version below.

<pre><code>\# Load the package
library(microbiome)  
\# Load simulated data 
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", data.dir = data.directory, log10 = TRUE)  
\# Calculate Wilcoxon test without p-value correction 
pval.raw <- check.wilcoxon(genus.matrix.log10.simulated, p.adjust.method = NULL)  
\# Calculate Wilcoxon test with BH p-value correction for genus.matrix
pval <- check.wilcoxon(genus.matrix.log10.simulated, p.adjust.method = "BH")  
\# Same, but click your way to the file through GUI
pval <- check.wilcoxon(fnam = NULL, p.adjust.method = "BH")  

\# Same, but specify file in function arguments
pval <- check.wilcoxon(fnam = "mypath/L2-nmf.tab", p.adjust.method = "BH")  
</pre></code>


### Command line examples

More flexibility and further options are available through command line. Modify the function arguments as needed:

<pre><code>\# Specify the groups (for paired test: check that the paired values are in the same order in both groups)
groups <- list(group1 = colnames(genus.matrix.log10.simulated)[1:3],
       	       group2 = colnames(genus.matrix.log10.simulated)[4:6])
\# Alternatively, read metadata from file. See
\# https://github.com/microbiome/microbiome/wiki/reading for details
\# groups <- lapply(split(metadata.simulated, metadata.simulated$group), function (x) {as.character(x$sampleID)})
\# Run Wilcoxon test for each phylotype between groups 1 and 2 (paired: TRUE/FALSE)
group1 <- groups[[1]]
group2 <- groups[[2]]
pval <- apply(genus.matrix.log10.simulated, 1, function (x) {wilcox.test(x[group1], x[group2], paired = FALSE)$p.value})  
\# Get false discovery rates (FDR); see help(p.adjust) for further options; defaults to Benjamini-Hochberg fdr
pval.adj <- p.adjust(pval, method = "fdr")  
\# Sort phylotypes by p-values
o <- order(pval)  
\# Arrange ordered results into table 
tab <- cbind(p.value = pval[o], FDR = pval.adj[o])  
\# Investigate the results
head(tab)
</pre></code>



   


