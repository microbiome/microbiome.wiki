# Miscellaneous preprocessing functions

### Retrieve and preprocess data from the MySQL database

[Preprocessing array data ('profiling script')](profiling)  
[Preprocessing HITChip atlas collection](atlas)  


### Probe-level operations 

[Probe-level preprocessing](probelevel)

### Split data into training and test samples

<pre><code>library(microbiome)
data("toydata-hitchip")
splitted.data <- pick.training.samples(metadata.simulated, training.fraction = 0.80, rseed = 1463)
</pre></code>



