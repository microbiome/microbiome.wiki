# Data preprocessing and I/O



* FetchHITChipAtlas: Preprocessing pipeline for the HITChip atlas; to fetch and preprocess HITChip atlas on one go, use the following (check MySQL database (db) parameters; expect 30-60 minutes processing time). Only for internal use. Usage example:

<pre><code>
library(microbiome)
atlas <- FetchHITChipAtlas(allowed.projects = my.projects, 
		  dbuser = 'username', dbpwd = 'passu', dbname = 'Phyloarray', 
		  result.path = "results")

</pre></code>


## Documentation coming soon

* pick.training.samples: Split data set into training and test samples
* run.profiling.script: Profiling main script
* read.profiling: read run.profiling.script output into R
* list.mysql.projects: List projects in MySQL database
* fetch.projects: Fetch projects from the phyloarray database
* fetch.samples: Fetch samples from the phyloarray database
* fetch.sample.info: Fetch sample information from HITChip atlas


