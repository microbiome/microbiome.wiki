### Clustering

[Hierarchical clustering](clustering)  
[Heatmaps](heatmap)  
[Interactive motionchart](motionchart)  

### Data projections

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes; see help(project.data) for details):  

<pre><code>library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
			              data.dir = data.directory, log10 = TRUE)

\# Note: transpose the data matrix into samples x features
proj <- project.data(t(genus.matrix.log10.simulated), type = "MDS.nonmetric")

\# Plot the projection
library(ggplot2); 
ggplot(aes(x = Comp.1, y = Comp.2), data = proj) + geom_point()

\# Plot the projection with sample names
plot(proj)
text(labels = rownames(proj), x = proj$Comp.1, y = proj$Comp.2)
</pre></code>


### Plotting trends

Plot subject age versus phylotype abundance with smoothed confidence intervals:

<pre><code>library(microbiome)
samples <- metadata.simulated$sampleID
age <- metadata.simulated$age
phylotype <- "Actinomycetaceae"
signal <- genus.matrix.log10.simulated[phylotype, samples]
df <- data.frame(age = age, hitchip = signal)
p <- vwReg(hitchip~age, df, shade = TRUE, mweight = TRUE)
p <- p + xlab("Age (y)") + ylab("HITChip Signal") + opts(axis.title.x = theme_text(size = 20), axis.title.y = theme_text(size = 20, angle = 90), axis.text.x = theme_text(size = 20), axis.text.y = theme_text(size = 20))
print(p)
</pre></code>




### Histogram, density, and latent class estimates

<pre><code>phylotype <- "Leminorella"
vec <- genus.matrix.log10.simulated[phylotype, ]
PhyloPlot(vec, title.text = phylotype, xlab.text = "HITChip signal")
</pre></code>



