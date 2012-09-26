## Description of data formats

This page shows how to define data matrices within R. To read data from files, see [this page](reading).


### Sample metadata

If you provide sample metadata in the standard format described below, you will have easier access to many [analysis tools](analysis). Sample metadata can be defined provided as data.frame, as in the simulated example:

<pre><code>library(microbiome)
data("toydata-hitchip") \# Load simulated data
print(head(metadata.simulated)) \# Check first metadata entries
</pre></code>


The metadata needs to contain the following fields: sampleID, subjectID, group, and time. Additional fields, such as age, gender, diet, etc. can be included. To create your own metadata, define the data.frame as follows:

<pre><code>N <- ncol(genus.matrix.log10.simulated)
data("toydata-hitchip") \# Load simulated data
metadata.simulated <- data.frame(list(
              sampleID = colnames(oligo.matrix.nolog.simulated),
	      subjectID = paste("subjectID", rep(1:4, 5)),
	      group = sample(paste("group", rep(1:4, 5))),
	      time = paste("group", rep(1:4, 5)),
              age = runif(N, 0, 100),
              gender = sample(c("M", "F"), N, replace = TRUE),
              diet = sample(c("Apricots", "Beverages", "Carrots"), N, replace = TRUE)))
</pre></code>

We can also add functions to read metadata directly from a text file. Kindly provide an example data set, and we will work it out :-)

### Generating simulated data

The simulated data for the package can be generated as follows:

<pre><code>library(microbiome)
data("toydata-hitchip")
data("phylogeny") 
output.file <- GenerateSimulatedData(oligo.matrix.nolog.simulated, phylogeny.info, output.file = "toydata-hitchip.rda")
</pre></code>