# Probe summarization

Each phylotype is targeted by multiple oligos. The probe-level
information is summarized to obtain the final abundancy estimates for
the phylotypes. Various summary measures are included in the ouput:

* **sum** Default option. Phylotype abundance is
calculated as a sum of the matching oligos. Cross-hybridizing oligos
that target multiple phylotypes are downweighted by the number of
targets.

* **rpa** Robust Probabilistic Averaging method quantifies
oligo-specific noise and downweights more noisy oligos.  Oligos with
multiple targets are also downweighted automatically.

* **ave** Average of the oligos. Does not take into account
cross-hybridization of the oligos with multiple targets. Provided for
backward compatibility.

* **nmf** Non-negative matrix factorization. Removes cross-hybridization effects based on oligo-phylotype mappings. Works on genus- and phylum levels (levels L1-L2).
