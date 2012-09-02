## Fetch data from the MySQL database

Executing run.profiling.script will guide you through data and parameter selection to extract and preprocess chip data from the MySQL database. The following examples assume that the phylochip MySQL database is installed. At the moment, this is only available on the shared database computer. Use the database computer to extract and preprocess the data files, then copy the output directory on your computer to use the [downstream analysis tools](documentation). To extract and preprocess the data for HITChip (on the database computer), use:

<pre><code>library(microbiome) 
params <- run.profiling.script("root", "array", "Phyloarray") 
</pre></code>

When working with PITChip or MITChip, replace the Phyloarray argument as follows: pitchipdb (new PITChip); Phyloarray_PIT (old PITChip); Phyloarray_MIT (MITChip). The run.profiling.script will write the result files (see below) into your specified output directory. Copy the output directory on your own computer. You can then read the output files in R with the [read.profiling](reading) function. For further analysis routines, see the [documentation page](analysis).


### Full description (protocol)

To analyse chip data, carry out the following steps on the database computer. This will take you through parameter selection steps. The
recommended default options will be highlighted. 

* Open R (version Rx64 2.12.2 at WUR)

* Type in R the following commands to fetch and preprocess HITChip data (for PITChip and MITChip, replace dbname (Phyloarray) with Phyloarray_PIT (old generation), pitchipdb (new PITChip), or Phyloarray_MIT, respectively):

<pre><code>library(microbiome)
params <- run.profiling.script("root", "array", "Phyloarray")
</pre></code>

1. Select folder for the output files 
1. Select the studies
1. Select samples (two or more)
1. Use default parameters, or select to change the defaults: 
  * Select phylogeny if multiple options are available for your Chip (Default: 16S)
  * Select whether to remove (TRUE) or keep (FALSE) non-specific oligos (Default: FALSE)
  * Select [normalization method](normalization) (Default: minmax. For details, see below)
1. Wait until preprocessing is completed (this can take 5-30 minutes)
1. As the preprocessing completes, clustering results will be displayed for Euclidean metric and Pearson correlation for oligo-level data at absolute and log10 domains  
1. Output files are in your selected folder (from step 1), including:
  * Profiling log: details of preprocessing parameters in text file (\<date\>_\<time\>_profiling_log.txt) and RData format (\<date\>_\<time\>_profiling_params.RData)
  * Phylotypes x samples data matrices. At absolute scale with alternative oligo summarization methods (sum, rpa, nmf, ave) and taxonomic levels (species, L2, L1). For MITChip, also L0 is provided. The data matrices are in the tab-separated \<level\>-\<method\>.tab files (for instance, L2-sum.tab). The 'sum' is the recommended default method. For details, see [Probe summarization](summarization) section. 
  * oligoprofile.tab (oligos vs. samples data matrix in the original scale; this file includes only those oligos that have passed the quality filtering steps)
  * phylogeny.info.tab (oligo-phylotype mappings and other oligo-specific information)
  * L2-oligoprofileClustering.png (oligos vs. samples heatmap; indicating the associated L2 groups). Reproduce and modify the image further using the [PlotPhylochipHeatmap](heatmap) function.


To extract and preprocess chip data with different parameters, rerun the run.profiling.script. After extraction and preprocessing with run.profiling.script, copy the output directory on your own computer. Further routines are available to reproduce and modify the L2-oligoprofileClustering.png (see [PlotPhylochipHeatmap](visualization)) and hierarchical clustering (see [calculate.hclust](clustering)) images. See also [further analysis routines](documentation). 





