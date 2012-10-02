# Wilcoxon test

Examples on comparing two sample groups based on simulated data. 
See [read.profiling](reading) to use your own data files:


### Graphical user interface 

Compare two sample groups and return adjusted p-values for each phylotype. This test uses unpaired Wilcoxon test with BH correction. For more options, see the command line version below.



```r
# Load the package
library(microbiome)

# Load simulated data
data.directory <- system.file("extdata/", package = "microbiome")
genus.matrix.log10.simulated <- read.profiling(level = "L2", method = "rpa", 
    data.dir = data.directory, log10 = TRUE)
```

```
## Logarithmizing the data
```

```r

# Calculate Wilcoxon test without p-value correction
pval.raw <- check.wilcoxon(genus.matrix.log10.simulated, p.adjust.method = NULL)
```

```
## Actinomycetaceae p-value: 0.7
```

```
## Aerococcus p-value: 0.7
```

```
## Aeromonas p-value: 0.2
```

```
## Akkermansia p-value: 0.2
```

```
## Alcaligenes faecalis et rel. p-value: 0.4
```

```
## Allistipes et rel. p-value: 1
```

```
## Anaerobiospirillum p-value: 1
```

```
## Anaerofustis p-value: 1
```

```
## Anaerostipes caccae et rel. p-value: 1
```

```
## Anaerotruncus colihominis et rel. p-value: 1
```

```
## Anaerovorax odorimutans et rel. p-value: 0.4
```

```
## Aneurinibacillus p-value: 0.7
```

```
## Aquabacterium p-value: 0.7
```

```
## Asteroleplasma et rel. p-value: 0.2
```

```
## Atopobium p-value: 0.2
```

```
## Bacillus p-value: 0.4
```

```
## Bacteroides fragilis et rel. p-value: 0.4
```

```
## Bacteroides intestinalis et rel. p-value: 0.4
```

```
## Bacteroides ovatus et rel. p-value: 0.4
```

```
## Bacteroides plebeius et rel. p-value: 0.4
```

```
## Bacteroides splachnicus et rel. p-value: 0.7
```

```
## Bacteroides stercoris et rel. p-value: 0.4
```

```
## Bacteroides uniformis et rel. p-value: 0.4
```

```
## Bacteroides vulgatus et rel. p-value: 0.2
```

```
## Bifidobacterium p-value: 1
```

```
## Bilophila et rel. p-value: 0.7
```

```
## Brachyspira p-value: 0.2
```

```
## Bryantella formatexigens et rel. p-value: 1
```

```
## Bulleidia moorei et rel. p-value: 0.4
```

```
## Burkholderia p-value: 0.4
```

```
## Butyrivibrio crossotus et rel. p-value: 0.7
```

```
## Campylobacter p-value: 0.4
```

```
## Catenibacterium mitsuokai et rel. p-value: 1
```

```
## Clostridia p-value: 0.1
```

```
## Clostridium cellulosi et rel. p-value: 1
```

```
## Clostridium colinum et rel. p-value: 0.7
```

```
## Clostridium difficile et rel. p-value: 0.2
```

```
## Clostridium felsineum et rel. p-value: 0.1
```

```
## Clostridium leptum et rel. p-value: 1
```

```
## Clostridium nexile et rel. p-value: 0.7
```

```
## Clostridium orbiscindens et rel. p-value: 0.2
```

```
## Clostridium ramosum et rel. p-value: 0.7
```

```
## Clostridium sphenoides et rel. p-value: 0.7
```

```
## Clostridium stercorarium et rel. p-value: 1
```

```
## Clostridium symbiosum et rel. p-value: 1
```

```
## Clostridium thermocellum et rel. p-value: 0.2
```

```
## Collinsella p-value: 0.2
```

```
## Coprobacillus catenaformis et rel. p-value: 0.7
```

```
## Coprococcus eutactus et rel. p-value: 1
```

```
## Corynebacterium p-value: 0.4
```

```
## Desulfovibrio et rel. p-value: 0.2
```

```
## Dialister p-value: 0.7
```

```
## Dorea formicigenerans et rel. p-value: 1
```

```
## Eggerthella lenta et rel. p-value: 0.1
```

```
## Enterobacter aerogenes et rel. p-value: 0.4
```

```
## Enterococcus p-value: 1
```

```
## Escherichia coli et rel. p-value: 0.4
```

```
## Eubacterium biforme et rel. p-value: 0.7
```

```
## Eubacterium cylindroides et rel. p-value: 0.7
```

```
## Eubacterium hallii et rel. p-value: 1
```

```
## Eubacterium limosum et rel. p-value: 0.4
```

```
## Eubacterium rectale et rel. p-value: 1
```

```
## Eubacterium siraeum et rel. p-value: 0.4
```

```
## Eubacterium ventriosum et rel. p-value: 1
```

```
## Faecalibacterium prausnitzii et rel. p-value: 1
```

```
## Fusobacteria p-value: 0.2
```

```
## Gemella p-value: 1
```

```
## Granulicatella p-value: 0.7
```

```
## Haemophilus p-value: 1
```

```
## Helicobacter p-value: 0.4
```

```
## Klebisiella pneumoniae et rel. p-value: 1
```

```
## Lachnobacillus bovis et rel. p-value: 1
```

```
## Lachnospira pectinoschiza et rel. p-value: 1
```

```
## Lactobacillus catenaformis et rel. p-value: 0.4
```

```
## Lactobacillus gasseri et rel. p-value: 0.7
```

```
## Lactobacillus plantarum et rel. p-value: 0.4
```

```
## Lactobacillus salivarius et rel. p-value: 0.4
```

```
## Lactococcus p-value: 0.7
```

```
## Leminorella p-value: 0.4
```

```
## Megamonas hypermegale et rel. p-value: 0.2
```

```
## Megasphaera elsdenii et rel. p-value: 0.4
```

```
## Methylobacterium p-value: 0.4
```

```
## Micrococcaceae p-value: 0.7
```

```
## Mitsuokella multiacida et rel. p-value: 0.2
```

```
## Moraxellaceae p-value: 0.2
```

```
## Novosphingobium p-value: 0.4
```

```
## Oceanospirillum p-value: 0.4
```

```
## Oscillospira guillermondii et rel. p-value: 1
```

```
## Outgrouping clostridium cluster XIVa p-value: 1
```

```
## Oxalobacter formigenes et rel. p-value: 1
```

```
## Papillibacter cinnamivorans et rel. p-value: 1
```

```
## Parabacteroides distasonis et rel. p-value: 0.7
```

```
## Peptococcus niger et rel. p-value: 0.2
```

```
## Peptostreptococcus anaerobius et rel. p-value: 1
```

```
## Peptostreptococcus micros et rel. p-value: 0.2
```

```
## Phascolarctobacterium faecium et rel. p-value: 0.7
```

```
## Prevotella melaninogenica et rel. p-value: 0.4
```

```
## Prevotella oralis et rel. p-value: 1
```

```
## Prevotella ruminicola et rel. p-value: 1
```

```
## Prevotella tannerae et rel. p-value: 0.4
```

```
## Propionibacterium p-value: 0.4
```

```
## Proteus et rel. p-value: 0.7
```

```
## Pseudomonas p-value: 0.2
```

```
## Roseburia intestinalis et rel. p-value: 1
```

```
## Ruminococcus bromii et rel. p-value: 0.7
```

```
## Ruminococcus callidus et rel. p-value: 1
```

```
## Ruminococcus gnavus et rel. p-value: 1
```

```
## Ruminococcus lactaris et rel. p-value: 1
```

```
## Ruminococcus obeum et rel. p-value: 0.7
```

```
## Serratia p-value: 0.7
```

```
## Sporobacter termitidis et rel. p-value: 0.4
```

```
## Staphylococcus p-value: 0.4
```

```
## Streptococcus bovis et rel. p-value: 0.4
```

```
## Streptococcus intermedius et rel. p-value: 0.4
```

```
## Streptococcus mitis et rel. p-value: 0.4
```

```
## Subdoligranulum variable at rel. p-value: 1
```

```
## Sutterella wadsworthia et rel. p-value: 0.7
```

```
## Tannerella et rel. p-value: 0.4
```

```
## Uncultured Bacteroidetes p-value: 1
```

```
## Uncultured Chroococcales p-value: 0.2
```

```
## Uncultured Clostridiales I p-value: 0.1
```

```
## Uncultured Clostridiales II p-value: 0.1
```

```
## Uncultured Mollicutes p-value: 0.1
```

```
## Uncultured Selenomonadaceae p-value: 0.7
```

```
## Veillonella p-value: 0.7
```

```
## Vibrio p-value: 0.2
```

```
## Weissella et rel. p-value: 0.7
```

```
## Wissella et rel. p-value: 1
```

```
## Xanthomonadaceae p-value: 0.7
```

```
## Yersinia et rel. p-value: 0.7
```

```r

# Calculate Wilcoxon test with BH p-value correction for genus.matrix
pval <- check.wilcoxon(genus.matrix.log10.simulated, p.adjust.method = "BH")
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Actinomycetaceae p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Aerococcus p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Aeromonas p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Akkermansia p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Alcaligenes faecalis et rel. p-value: 0.121183272837463
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Allistipes et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Anaerobiospirillum p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Anaerofustis p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Anaerostipes caccae et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Anaerotruncus colihominis et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Anaerovorax odorimutans et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Aneurinibacillus p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Aquabacterium p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Asteroleplasma et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Atopobium p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bacillus p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bacteroides fragilis et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bacteroides intestinalis et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bacteroides ovatus et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bacteroides plebeius et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bacteroides splachnicus et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bacteroides stercoris et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bacteroides uniformis et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bacteroides vulgatus et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bifidobacterium p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bilophila et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Brachyspira p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bryantella formatexigens et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Bulleidia moorei et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Burkholderia p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Butyrivibrio crossotus et rel. p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Campylobacter p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Catenibacterium mitsuokai et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridia p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium cellulosi et rel. p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium colinum et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium difficile et rel. p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium felsineum et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium leptum et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium nexile et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium orbiscindens et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium ramosum et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium sphenoides et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium stercorarium et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium symbiosum et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Clostridium thermocellum et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Collinsella p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Coprobacillus catenaformis et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Coprococcus eutactus et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Corynebacterium p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Desulfovibrio et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Dialister p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Dorea formicigenerans et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Eggerthella lenta et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Enterobacter aerogenes et rel. p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Enterococcus p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Escherichia coli et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Eubacterium biforme et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Eubacterium cylindroides et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Eubacterium hallii et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Eubacterium limosum et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Eubacterium rectale et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Eubacterium siraeum et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Eubacterium ventriosum et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Faecalibacterium prausnitzii et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Fusobacteria p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Gemella p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Granulicatella p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Haemophilus p-value: 0.121183272837463
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Helicobacter p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Klebisiella pneumoniae et rel. p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Lachnobacillus bovis et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Lachnospira pectinoschiza et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Lactobacillus catenaformis et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Lactobacillus gasseri et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Lactobacillus plantarum et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Lactobacillus salivarius et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Lactococcus p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Leminorella p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Megamonas hypermegale et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Megasphaera elsdenii et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Methylobacterium p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Micrococcaceae p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Mitsuokella multiacida et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Moraxellaceae p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Novosphingobium p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Oceanospirillum p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Oscillospira guillermondii et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Outgrouping clostridium cluster XIVa p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Oxalobacter formigenes et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Papillibacter cinnamivorans et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Parabacteroides distasonis et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Peptococcus niger et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Peptostreptococcus anaerobius et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Peptostreptococcus micros et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Phascolarctobacterium faecium et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Prevotella melaninogenica et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Prevotella oralis et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Prevotella ruminicola et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Prevotella tannerae et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Propionibacterium p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Proteus et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Pseudomonas p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Roseburia intestinalis et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Ruminococcus bromii et rel. p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Ruminococcus callidus et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Ruminococcus gnavus et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Ruminococcus lactaris et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Ruminococcus obeum et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Serratia p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Sporobacter termitidis et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Staphylococcus p-value: 0.121183272837463
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Streptococcus bovis et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Streptococcus intermedius et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Streptococcus mitis et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Subdoligranulum variable at rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Sutterella wadsworthia et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Tannerella et rel. p-value: 1
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Uncultured Bacteroidetes p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Uncultured Chroococcales p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Uncultured Clostridiales I p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Uncultured Clostridiales II p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Uncultured Mollicutes p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Uncultured Selenomonadaceae p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Veillonella p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Vibrio p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Weissella et rel. p-value: 0.50655516904904
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Wissella et rel. p-value: 0.824778095082513
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Xanthomonadaceae p-value: 0.268285883677117
```

```
## Warning: cannot compute exact p-value with ties
```

```
## Yersinia et rel. p-value: 0.50655516904904
```

```r

# Same, but click your way to the file through GUI
pval <- check.wilcoxon(fnam = NULL, p.adjust.method = "BH")
```

```
## Error: invalid 'description' argument
```

```r

# Same, but specify file in function arguments
pval <- check.wilcoxon(fnam = "mypath/L2-nmf.tab", p.adjust.method = "BH")
```

```
## Warning: cannot open file 'mypath/L2-nmf.tab': No such file or directory
```

```
## Error: cannot open the connection
```


### Command line examples

More flexibility and further options are available through command line. Modify the function arguments as needed:


```r
# Specify the groups (for paired test: check that the paired values are in
# the same order in both groups)
groups <- list(group1 = colnames(genus.matrix.log10.simulated)[1:3], group2 = colnames(genus.matrix.log10.simulated)[4:6])

# Alternatively, read metadata from file. See
# https://github.com/microbiome/microbiome/wiki/reading for details groups
# <- lapply(split(metadata.simulated, metadata.simulated$group), function
# (x) {as.character(x$sampleID)}) Run Wilcoxon test for each phylotype
# between groups 1 and 2 (paired: TRUE/FALSE)
group1 <- groups[[1]]
group2 <- groups[[2]]
pval <- apply(genus.matrix.log10.simulated, 1, function(x) {
    wilcox.test(x[group1], x[group2], paired = FALSE)$p.value
})
# Get false discovery rates (FDR); see help(p.adjust) for further options;
# defaults to Benjamini-Hochberg fdr
pval.adj <- p.adjust(pval, method = "fdr")

# Sort phylotypes by p-values
o <- order(pval)

# Arrange ordered results into table
tab <- cbind(p.value = pval[o], FDR = pval.adj[o])

# Investigate the results
head(tab)
```

```
##                                   p.value    FDR
## Akkermansia                           0.1 0.4643
## Alcaligenes faecalis et rel.          0.1 0.4643
## Anaerotruncus colihominis et rel.     0.1 0.4643
## Aquabacterium                         0.1 0.4643
## Bacteroides intestinalis et rel.      0.1 0.4643
## Bacteroides splachnicus et rel.       0.1 0.4643
```


