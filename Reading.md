## Load simulated example data 

The ready-made example data contains the following elements to test the examples: 
 * sample metadata: metadata.simulated
 * oligo-level data matrix: oligo.matrix.nolog.simulated
 * L2 data matrix: genus.matrix.log10.simulated

The files are located through the microbiome package. The examples below show how to read these example files. To use your own files, just replace the file paths accordingly.


## Read metadata from file

An easy way to provide sample metadata is to create a tab-separated 
metadata file. You can create the file in Excel, for instance, then export 
to tab-separated csv format. If you wish to benefit from ready-made analysis tools, you should use standard field names that the tools can recognize. The standard (and self-explanatory) field names include 'sampleID', 'time', 'subjectID', 'group', 'gender', 'diet', 'age'. In addition, you can include further fields and name them freely. See this [example file](https://raw.github.com/microbiome/microbiome/master/inst/extdata/metadata.tab). 

The example metadata file can be read from the microbiome package with:


```r
library(microbiome)

# Path to example data. You can replace this with your own directory.
data.directory <- system.file("extdata/", package = "microbiome")
metadata.example.file <- paste(data.directory, "/metadata.tab", sep = "")

# Read the file
metadata.simulated <- read.csv(metadata.example.file, sep = "\t", as.is = TRUE)
```



## Read data from the profiling script output

The following examples show how to read preprocessed H/M/PitChip data
from [run.profiling.script](profiling) output directory into R.  The
examples assume that you have produced the
'data.directory' output directory on the shared MySQL
database computer using [run.profiling.script](profiling). Copy this
output directory on your own computer to carry out [further
analysis](analysis). The examples below demonstrate how to read
preprocessed data from the data directory.

Pay attention to logarithmized data. Some methods require data in the
original scale, some in log10 domain. Erroneous choices can lead to
misleading interpretations. The appropriate function help pages help
with the correct choices.



```r
# Load the package
library(microbiome)

# Read your desired data file using the GUI
genus.matrix.log10 <- read.profiling(log10 = TRUE)
```

```
## Error: argument is of length zero
```

```r

# Same but specify the data on command line.  Replace the data.directory
# with the directory where your own data is stored.
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Logarithmizing the data
```

```r

# Oligo level data in original domain: specifying the data directory on
# command line
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)

# Oligo-phylogeny mapping table
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)
```



### Read data from the old profiling script versions


```r
# Load the package
library(microbiome)

# Read L2 sum in log10
L2.log10 <- read.profiling(level = "L2", method = "sum", data.dir = "data.directory/", 
    log10 = TRUE)
```

```
## Warning: cannot open file 'data.directory//L2-sum.tab': No such file or
## directory
```

```
## Error: cannot open the connection
```

```r

# Read species ave in log10
L2.log10 <- read.profiling(level = "species", method = "ave", data.dir = "data.directory/", 
    log10 = TRUE)
```

```
## Warning: cannot open file 'data.directory//species-ave.tab': No such file
## or directory
```

```
## Error: cannot open the connection
```

```r

# Oligo level data in original domain
oligo.nolog <- read.profiling(level = "oligo", data.dir = "data.directory/", 
    log10 = FALSE)
```

```
## Warning: cannot open file 'data.directory//oligoprofile.tab': No such file
## or directory
```

```
## Error: cannot open the connection
```






