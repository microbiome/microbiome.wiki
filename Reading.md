## Reading data from profiling script output

The examples are with example files. To use your own files, just
replace the file paths accordingly (setting path to the profiling
output directory). Note that fRPA is the recommended default method
for oligo summarization (kindly cite [this
article](http://www.computer.org/csdl/trans/tb/2011/01/ttb2011010217-abs.html)). This
has systematically outperformed sum and ave in benchmarking tests.


```r
# Load the package
library(microbiome, quietly = TRUE)

# Same but specify the data on command line.  Replace the data.directory
# with the directory where your own data is stored.
data.directory <- system.file("extdata", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "frpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Error: cannot open the connection
```

```r

# Oligo level data in original domain: specifying the data directory on
# command line
oligo.matrix.nolog.simulated <- read.profiling(level = "oligo", data.dir = data.directory, 
    log10 = FALSE)

# Oligo-phylogeny mapping table
phylogeny.info <- read.profiling(level = "phylogeny.info", data.dir = data.directory)
```


## Read metadata from file

An easy way to provide sample metadata is to create a tab-separated 
metadata file. You can create the file in Excel, export 
it to tab-separated csv format. The standard (and self-explanatory) field names include 'sampleID', 'time', 'subjectID', 'group', 'gender', 'diet', 'age'. You can leave these out include further fields. See this [example file](https://raw.github.com/microbiome/microbiome/master/inst/extdata/metadata.tab). 

The example metadata file can be read from the microbiome package with:


```r
library(microbiome)

# Path to example data. You can replace this with your own directory.
data.directory <- system.file("extdata", package = "microbiome")
metadata.example.file <- paste(data.directory, "/metadata.tab", sep = "")

# Read the file
metadata.simulated <- read.csv(metadata.example.file, sep = "\t", as.is = TRUE)
```






## Read data from old profiling script versions


```r
# Load the package
library(microbiome)

# Read L2 sum in log10
L2.log10 <- read.profiling(level = "L2", method = "sum", data.dir = "data.directory/", 
    log10 = TRUE)

# Oligo level data in original domain
oligo.nolog <- read.profiling(level = "oligo", data.dir = "data.directory/", 
    log10 = FALSE)
```


