### Univariate Gaussian mixture model

Example on fitting and visualizing Variational Dirichlet process univariate Gaussian mixture. Kindly cite [this article](http://bioinformatics.oxfordjournals.org/content/early/2010/09/02/bioinformatics.btq500.abstract.html?ijkey=N1zzjtUBRng3wCM&keytype=ref).


```r
library(netresponse)

# Generate simulated bimodal univariate data
x <- c(rnorm(200), rnorm(200, mean = 5))

# Variational Dirichlet process univariate Gaussian mixture
m <- mixture.model(x, mixture.method = "vdp", max.responses = 10)

# Plot the data and estimated modes
p <- PlotMixtureUnivariate(x, means = m$mu, sds = m$sd, ws = m$w, binwidth = 0.1, 
    qofz = m$qofz)
print(p)
```

![plot of chunk LCA1](figure/LCA1.png) 


### Multivariate Gaussian mixture model

Example on fitting and visualizing Variational Dirichlet process multivariate Gaussian mixture. Kindly cite [this article](http://bioinformatics.oxfordjournals.org/content/early/2010/09/02/bioinformatics.btq500.abstract.html?ijkey=N1zzjtUBRng3wCM&keytype=ref).


```r
library(netresponse)

# Generate simulated data with three Gaussian modes
set.seed(3488400)
Ns <- 200
Nd <- 2
D <- rbind(matrix(rnorm(Ns * Nd, mean = 0), ncol = Nd), matrix(rnorm(Ns * Nd, 
    mean = 3), ncol = Nd), cbind(rnorm(Ns, mean = -3), rnorm(Ns, mean = 3)))

# Fit the mixture
m <- mixture.model(D, mixture.method = "vdp", pca.basis = FALSE)

# Plot the data and estimated modes. If data dimensionality exceeds 2, the
# results are visualized on PCA projection (with pca.basis = TRUE the data
# is projected on PCA coordinates; without loss of information. This trick
# can help to avoid overlearning as the variational mixture relies on
# diagonal covariance matrices, so the ellipsoidal axes of the Gaussian
# modes are parallel to the coordinate axes.)
p <- PlotMixtureMultivariate(D, means = m$mu, sds = m$sd, ws = m$w, modes = apply(m$qofz, 
    1, which.max))
```

![plot of chunk LCA2](figure/LCA21.png) 

```r
print(p)
```

![plot of chunk LCA2](figure/LCA22.png) 

