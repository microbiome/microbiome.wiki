### Interactive motioncharts

Plot a Motion Chart using googleVis package. Pay attention to the instruction details below, otherwise the example won't work. To try out the examples, first read in the data (metadata.simulated and genus.matrix.log10.simulated - see the instructions [here](reading). Then carry out the analysis:


```r
library(microbiome)

# Load simulated example data. To use your own data, check howto at:
# https://github.com/microbiome/microbiome/wiki/reading
data.directory <- system.file("extdata/", package = "microbiome")
metadata.example.file <- paste(data.directory, "/metadata.tab", sep = "")
metadata.simulated <- read.csv(metadata.example.file, sep = "\t", as.is = TRUE)
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Logarithmizing the data
```

```r

# Combine phylotype profiling data and sample metadata
df <- cbind(metadata.simulated, t(genus.matrix.log10.simulated))

# Plot a Motion Chart using googleVis - package Note: requires flash and
# internet connection use install.packages('googleVis') to install the
# library if needed
library(googleVis)
```

```
## Loading required package: RJSONIO
```

```
## Welcome to googleVis version 0.2.17
## 
## Please read the Google API Terms of Use before you use the package:
## http://code.google.com/apis/terms/index.html
## 
## Type ?googleVis to access the overall documentation and
## vignette('googleVis') for the package vignette. You can execute a demo of
## the package via: demo(googleVis)
## 
## More information is available on the googleVis project web-site:
## http://code.google.com/p/google-motion-charts-with-r/
## 
## Contact: <rvisualisation@gmail.com>
## 
## To suppress the this message use:
## suppressPackageStartupMessages(library(googleVis))
```

```r

# Form a motion chart from example data NOTE: the data set must be given
# as data.frame which can contain NUMERIC and CHARACTER fields (NO
# FACTORS, NOR LOGICAL variables!).  The FIRST FOUR FIELDS must be
# provided in the following order: idvar, timevar, two numeric fields,
# then any number of numeric and character fields
# 
# NOTE: the plot shows only the first time point.  Replace the time field
# with a constant to plot all in one figure using df$time <- rep(1,
# nrow(df))

# See help(gvisMotionChart) for further details
mchart <- gvisMotionChart(df, idvar = "sampleID", timevar = "time")

# Plot immediately (opens in browser, requires flash)
plot(mchart)
```

```
## starting httpd help server ...
```

```
## done
```


Save as html (needs javascript to open!). NOTE: html file viewing does not work locally - store the html file on server and view through internet:


```r
print(mchart, file = "~/MotionChart.html")
```


