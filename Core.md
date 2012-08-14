Core analysis examples:

<pre><code>
# Load toy data
library(microbiome)
data("toydata-hitchip")
dat <- genus.matrix

# Core
core <- createCore(dat, I.thr = 1.8)

# Bootstrap  
bs <- bootstrap.microbes(dat, Nsample = ncol(dat), minPrev = 2, I.thr = low.thresh, Nboot = nb, ncore = 1)
  
# Rarefaction curve
rf.count <- sapply(1:ncol(dat), function (i) {bootstrap.microbecount(dat, minprev = 1, Nsample = i, I.thr = low.thresh, Nboot = nb, ncore = 1)})

# Rarefaction curve - core size
rf.core <- sapply(1:ncol(dat), function (i) {bootstrap.microbecount(dat, minprev = i, Nsample = i, I.thr = low.thresh, Nboot = nb, ncore = 1)})

# Core plot 3D
tmp <- Core3D(core, nam, writedir)

# Core plot 2D
tmp <- Core2D(core, nam, writedir)

# Print core frequencies
fnam <- paste(writedir, "SpeciesCoreFrequencies.", nam, ".txt", sep = "")
write.table(bs, file = fnam, sep = "\t", row.names = F, quote = F)

# Plot bootstrap
fnam <- plot_cumulative(bs, writedir, nam, ylim = c(-1,1), phylogeny = phylogeny)

# Plot rarefactions
plot(1:ncol(dat), rf.count[2,], type = "l", ylim = range(rf.count), xlab = "Sample size", ylab = "# species detected")
lines(as.numeric(rf.count[1,]), lty = "dashed")
lines(as.numeric(rf.count[3,]), lty = "dashed")

# Plot rarefactions core
plot(1:ncol(dat), rf.core[2,], type = "l", ylim = range(rf.core), xlab = "Sample size", ylab = "# species present in all")
lines(rf.core[1,], lty = "dashed")
lines(rf.core[3,], lty = "dashed")
 
</pre></code>
