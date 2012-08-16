### Phylogeny

Enrichment of higher phylogenetic levels among given phylotype list:

* Phylogeneticenrichments


Calculate HITChip phylogenetic tree for a given level using (assuming you have the required data files):

<pre><code>
f.phylomap  <- "HCphylogeny.tab.gz"
f.phylodist <- "HITChip.dismat.gz"
pd <- hitchip.phylodistance("level 2", f.phylomap, f.phylodist)
</pre></code>
