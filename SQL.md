### Read data from SQL database

Read MySQL data for specified projects


```r
library(HITChipDB)

proj <- c("My.Project1")
dbuser = "myusername"
dbpwd = "mypasswd"

# Get sample information matrix for the selected projects
project.info <- fetch.sample.info(proj, dbuser = dbuser, dbpwd = dbpwd, dbname = "Phyloarray", 
    host = NULL, port = NULL)
```


List projects in MySQL database


```r
projs <- list.mysql.projects(dbuser, dbpwd, dbname, host = NULL, port = NULL)
```


