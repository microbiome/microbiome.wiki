### Update R packages

Always [update R packages](update) before the analysis.

### Read data from SQL database

Read MySQL data for specified projects (request usernames, passwords, etc. from the admins):


```r
library(HITChipDB) 

proj <- c("MetaHIT") # List projects to be extracted; see list.mysql.projects for a complete list
dbuser = "myusername"; # Request username from the admins
dbpwd = "mypasswd";    # Request password from the admins
host <- NULL; # Used with HITChip FTP server; ask details from admins
port <- NULL; # Used with HITChip FTP server; ask details from admins

# Get sample information matrix for the selected projects	
project.info <- fetch.sample.info(proj, dbuser = dbuser, dbpwd = dbpwd, dbname = "Phyloarray", host = host, port = port)
```


### List projects in MySQL database


```r
projs <- list.mysql.projects(dbuser, dbpwd, dbname, host = NULL, port = NULL)
```


### Further SQL functions to be documented

The following functions are also available:

* get.phylogeny.info: from the MySQL db
* fetch.projects: Fetch projects from the phyloarray MySQL database
* fetch.samples: Fetch samples from the phyloarray MySQL database
* fetch.sample.info: Fetch sample information from HITChip atlas
