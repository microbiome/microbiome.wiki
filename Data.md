## Description of data formats

This page shows how to define data matrices within R. To read data from files, see [this page](reading).


### Sample metadata

If you provide sample metadata in the standard format described below, you will have easier access to many [analysis tools](analysis). Sample metadata can be defined provided as data.frame, as in the simulated example:

<pre><code>library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
metadata.example.file <- paste(data.directory, "/metadata.tab", sep = "")
metadata.simulated <- read.csv(metadata.example.file, sep = "\t", as.is = TRUE)
print(head(metadata.simulated)) \# Check first metadata entries
</pre></code>

The metadata needs to contain the following fields: sampleID, subjectID, group, and time. Additional fields, such as age, gender, diet, etc. can be included. To create your own metadata, define the data.frame. Here we show an example with the simulated data:

<pre><code>\# Define data directory where the files can be found
profiling.output.directory <- system.file("extdata/", package = "microbiome")  
\# Read logarithmized L2-nmf data (phylotypes vs. samples):
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "nmf", data.dir = profiling.output.directory, log10 = TRUE)  
\# Determine sample size
N <- ncol(genus.matrix.log10.simulated)
\# Create some random sample information for the metadata
metadata.simulated <- data.frame(list(
              sampleID = colnames(oligo.matrix.nolog.simulated),
	      subjectID = paste("subjectID", rep(1:4, 5)),
	      group = sample(paste("group", rep(1:4, 5))),
	      time = paste("group", rep(1:4, 5)),
              age = runif(N, 0, 100),
              gender = sample(c("M", "F"), N, replace = TRUE),
              diet = sample(c("Apricots", "Beverages", "Carrots"), N, replace = TRUE)))
</pre></code>

We can also add functions to read metadata directly from a text file. Kindly provide an example data set, and we can work it out..

### Generating simulated data

The simulated data for the package can be generated as follows:

<pre><code>library(microbiome)
data.directory <- system.file("extdata/", package = "microbiome")
metadata.example.file <- paste(data.directory, "/metadata.tab", sep = "")
metadata.simulated <- read.csv(metadata.example.file, sep = "\t", as.is = TRUE)
genus.matrix.log10 <- read.profiling(level = "L2", method = "rpa", data.dir = profiling.output.directory, log10 = TRUE)  
oligo.matrix.nolog <- read.profiling(level = "oligo", data.dir = profiling.output.directory, log10 = FALSE)  
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = profiling.output.directory)
output.file <- GenerateSimulatedData(oligo.matrix.nolog.simulated, phylogeny.info, output.file = "toydata-hitchip.rda")
</pre></code>

