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

Plot a Motion Chart using googleVis package. Pay attention to the instruction details below, otherwise the example won't work.

<pre><code>library(microbiome)
data("toydata-hitchip")
df <- cbind(metadata.simulated, t(genus.matrix.log10.simulated))
df$constant <- rep(1, nrow(df))
i <- sapply(df, is.factor); 
df[i] <- lapply(df[i], as.character)  
\# Plot a Motion Chart using googleVis - package
\# Note: requires flash and internet connection
\# use install.packages("googleVis") to install the library if needed
library(googleVis)  
\# Form a motion chart from example data
\# NOTE: the data set ('Fruits' in this example) must be given as data.frame
\# which can contain NUMERIC and CHARACTER fields
\# (NO FACTORS, NOR LOGICAL variables!).
\# The FIRST FOUR FIELDS must be provided in the following order:
\# idvar, timevar, two numeric fields, then any number of numeric and character fields
\# See help(gvisMotionChart) for details
mchart <- gvisMotionChart(df, idvar = "sampleID", timevar = "constant")  
\# Plot immediately (opens in browser, requires flash)
plot(mchart)  
\# Save as html (needs javascript to open!) 
\# NOTE: html file viewing does not work locally - store the html file on server and view through internet
print(mchart, file="~/MotionChart.html")
</pre></code>

