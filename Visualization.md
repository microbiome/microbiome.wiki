### Clustering

[Hierarchical clustering](clustering)  
[Heatmaps](heatmap)  

### Data projections

Project high-dimensional data on two-dimensional plane by various methods including PCA, MDS, Sammons mapping etc. (for visualization purposes; see help(project.data) for details):  

<pre><code>library(microbiome)
data("toydata-hitchip") \# genus.matrix.log10.simulated
proj <- project.data(genus.matrix.log10.simulated, type = "MDS.nonmetric")
</pre></code>



