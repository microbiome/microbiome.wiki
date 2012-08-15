
## Fetching data from the MySQL database

The profiling script is executed with a single R command. 
The program will guide you through data and parameter selection. 
The following examples require that the phylochip
MySQL database is installed. For HITChip, use:

<pre><code>
library(microbiome) 
params <- run.profiling.script("root", "array", "Phyloarray") 
</pre></code>

For PITChip and MITChip use Phyloarray_PIT or Phyloarray_MIT, respectively.


### Detailed protocol

To analyse chip data, carry out the following steps on the database
computer. This will take you through parameter selection steps. The
recommended default options will be highlighted.

* Open R (version Rx64 2.12.2 at WUR)

* Type in R the following commands to fetch and preprocess HITChip data (for
PITChip and MITChip, replace dbname (Phyloarray) with Phyloarray_PIT
(old generation), pitchipdb (new PITChip), or Phyloarray_MIT,
respectively):

<pre><code>
library(microbiome)
params <- run.profiling.script("root", "array", "Phyloarray")
</pre></code>

* Select folder for output files 
* Select Study
* Select Samples (two or more)
* Select phylogeny if multiple options are available for your Chip (standard: 16S)
* Select whether to remove ("Yes") or keep ("No") non-specific oligos (Default: "No")
* Select [normalization method](normalization) (Default: Min/Max. For details, see below)
* Select default plotting parameters: 
    * Colour scale (standard: white/blue)
    * Taxonomic level to display in the graph (standard: level 1)
    * Clustering metric (standard: Pearson correlation coefficient)
    * Whether to display tree in graph
    * Percentage of tree height to total figure (standard 12)
    * Font size (standard 12)
* Wait until preprocessing is completed (typically within 5-30 minutes). 
* After preprocessing is finished, 2 raw and log 10 clustering results will be displayed.
* Output files are in your selected folder (from step 4), including:
    * Profiling log (txt file)
    * Phylotypes x samples data matrices at absolute scale for two alternative oligo summarization methods
    (sum, rpa) and taxonomic levels (species, level 2, level 1). For MITChip, also level 0 is provided. The data matrices are
    in the *.tab files which can also be opened with Excel. By default, you
    can use the sum version. For details, see Probe summarization
    section below. If you need logarithmized scale, this has to be done separately. 
    * oligoprofile.tab (oligos vs. samples data matrix in the original scale)
    * phylogenyinfo.tab 
    * oligoprofileClustering.png

* To preprocess the data with different parameters, rerun the complete 
  run.profiling.script

* Use other functions to 
    * [read output data](Reading.md)    
    * [analyze output data](Analysis.md)
    * [visualize output data](Visualization.md)

