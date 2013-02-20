## Overview

The HITChip/MITChip/PITChip database is currently installed only on
the shared database computer. The instructions on this page apply only
for the specific database computers, where the MySQL chip database has
been installed. Experimental FTP connection is also available.

The preprocessed data files will be stored into the output directory
which you specify during preprocessing. To carry out further analysis
on your data, copy the output directory on your own computer and use
the tools in the microbiome R package to [read](reading) and
[analyse](analysis) the preprocessed chip data.

## Extract data from the MySQL database ('profiling')

Run the following commands in R (on a computer with access to the
database). You can request the username, password, database name and
port from the [admins](contact). Then you also need make ssh port
forwarding, ask for more instructions:

<pre><code>
# Update HITChipDB package
library(devtools) 
install_github(repo = "HITChipDB", username = "microbiome")

# Load the package
library(HITChipDB)

# Run profiling script (over FTP)
# NOTE: need to ssh port forwarding for localhost first !
params <- run.profiling.script(dbuser = "root", dbpwd = "array", dbname = "Phyloarray", host = '127.0.0.1', port = 123456) 

# Alternative option: run profiling script (local database)
# params <- run.profiling.script("root", "array", "Phyloarray") 
</pre></code>

The program will guide you through preprocessing by asking to specify
the projects, samples, and preprocessing parameters. 

If needed, you can reproduce and modify the
L2-oligoprofileClustering.png (see [PlotPhylochipHeatmap](heatmap))
and hierarchical clustering (see [calculate.hclust](clustering))
images generated during profiling.

The program will write the result files into your specified output
directory. Copy this output directory to your own computer. You can
then read the output files in R with the [read.profiling](reading)
function and [analyse them further](analysis).


## Working with PITChip or MITChip?

When working with PITChip or MITChip, replace the Phyloarray argument
as follows: pitchipdb (new PITChip); Phyloarray_PIT (old PITChip);
Phyloarray_MIT (MITChip). For full details of the preprocessing
protocol, see [full instructions](protocol).






