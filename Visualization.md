### Clustering

[Hierarchical clustering](clustering)  
[Heatmaps](heatmap)  

### Data projections

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes; see help(project.data) for details):  

<pre><code>library(microbiome)
data("toydata-hitchip") \# genus.matrix.log10.simulated: L2 vs. samples
\# Note: transpose the data matrix into samples x features
proj <- project.data(t(genus.matrix.log10.simulated), type = "MDS.nonmetric")
\# Plot the projection
library(ggplot2); ggplot(aes(x = Comp.1, y = Comp.2), data = proj) + geom_point()
\# Plot the projection with sample names
plot(proj)
text(labels = rownames(proj), x = proj$Comp.1, y = proj$Comp.2)
</pre></code>


### Plotting trends

Plot subject age versus phylotype abundance with smoothed confidence intervals:

<pre><code>library(microbiome)
samples <- rownames(metadata.simulated)
age <- metadata.simulated[samples,"age"]
phylotype <- "Actinomycetaceae"
signal <- genus.matrix.log10.simulated[phylotype, samples]
df <- data.frame(age = age, hitchip = signal)
p <- vwReg(hitchip~age, df, shade = TRUE, mweight = TRUE)
p <- p + xlab("Age (y)") + ylab("HITChip Signal") + opts(axis.title.x = theme_text(size = 20), axis.title.y = theme_text(size = 20, angle = 90), axis.text.x = theme_text(size = 20), axis.text.y = theme_text(size = 20))
print(p)
</pre></code>


### Interactive motioncharts

Experimental instructions, to be polished:

<pre><code>library(microbiome)
df <- cbind(metadata.simulated, t(genus.matrix.log10.simulated))
df$constant <- rep(1, nrow(df))
i <- sapply(df, is.factor); 
df[i] <- lapply(df[i], as.character)  
\# Plot a Motion Chart using googleVis -package
library(googleVis)
mchart <- gvisMotionChart(df, idvar="sampleID", timevar="constant")  
\# Plot immediately (opens in browser)
plot(mchart)  
\# Save as html (needs javascript to open!) 
print(mchart, file="~/MotionChart.html")
</pre></code>
