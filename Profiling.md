## Overview

The instructions on this page assume access to the MySQL database.

## Extract data from the MySQL database ('profiling')

The preprocessed data files will be stored into the output directory
which you specify during preprocessing. 

Run the following commands in R (on a computer with access to the
database). You can request the username, password, database name and
port from the [admins](contact). Then you also need make ssh port
forwarding, ask for more instructions. The program will guide you
through preprocessing by asking to specify the projects, samples, and
preprocessing parameters.


```r
# Update HITChipDB package library(devtools)
install_github(repo = "HITChipDB", username = "microbiome")

# Load the package
library(HITChipDB)

# Run profiling script (over FTP) NOTE: need to ssh port forwarding for
# localhost first !
params <- run.profiling.script(dbuser = "root", dbpwd = "array", dbname = "Phyloarray", 
    host = "127.0.0.1", port = 123456)
```

```
## Error: RS-DBI driver: (Failed to connect to database: Error: Can't connect
## to MySQL server on '127.0.0.1' (111) )
```

```r

# Alternative option: run profiling script (local database) params <-
# run.profiling.script('root', 'array', 'Phyloarray')
```



## Downstream data analysis

The program will write the result files into your specified output
directory. You can then read the output files in R with the
[read.profiling](reading) function and [analyse them
further](analysis).

If needed, you can reproduce and modify the
L2-oligoprofileClustering.png (see [PlotPhylochipHeatmap](heatmap))
and hierarchical clustering (see [calculate.hclust](clustering))
images generated during profiling.


## Working with PITChip or MITChip?

When working with PITChip or MITChip, replace the Phyloarray argument
as follows: pitchipdb (new PITChip); Phyloarray_PIT (old PITChip);
Phyloarray_MIT (MITChip). For full details of the preprocessing
protocol, see [full instructions](protocol).






