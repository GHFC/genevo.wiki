### Bootstrapping

The bootstrapping is a statistics method that relies on random sampling replacement (see on [Wikipedia](https://en.wikipedia.org/wiki/Bootstrapping_(statistics))).

In our case, for each permutation, we took randomly the same number of genes as in the sample within the total set of genes with non-missing dN/dS.

We correct for CCDS length and GC content by bootstrap re-sampling method. The related empirical p-value was calculated according to this formula:

[[images/pvalue-formula.png|alt=P-value formula]]

### Brain regions

The 4 regions of the brain were previously defined by [Lin et al. NEURON 2015](http://www.sciencedirect.com/science/article/pii/S0896627315000367) using co-expression networks.

* **Region 1**: temporal cortex, primary visual cortex, primary auditory cortex, posterior and inferior parietal cortex.
* **Region 2**: prefrontal cortex, primary motor cortex, primary somatosensory cortex.
* **Region 3**: striatum, hippocampus, amygdala.
* **Region 4**: thalamus, cerebellum.

### Expression specificity

Expression levels normalized across tissues for each gene. This parameter indicates how each gene is specifically expressed in a given organ/tissue.

### dN

The number of non-synonymous changes per non-synonymous sites between two homologous sequences.
It indicates the degree of difference between those two sequences at non-synonymous sites.

### dS

The number of synonymous changes per synonymous sites between two homologous sequences.
It indicates the degree of difference between those two sequences at synonymous sites.

### dN/dS

**Also known as Ka/Ks ratio or ω.**

The ratio between dN and dS, used to estimate how much non-neutral (non-synonymous) evolution has happened relative to neutral (synonymous) evolution for a gene.

* **if dN/dS < 1** : Negative selection, the CDS of the gene is "constrained". This means that most non-synonymous changes are eliminated during evolution.

* **if dN/dS > 1** : Positive selection, the CDS of the gene is evolving. This suggests that non-synonymous changes could be selected during evolution. It is also known as Darwinian selection.

* **if dN/dS ~ 1** : The gene is evolving neutrally.

### Introgression

Measure of transfer of genetic information from Neanderthal to *Homo sapiens* as a result of hybridization between them and repeated back-crossing. Here, it is measured as the probability of *Homo sapiens* to have alleles from Neanderthal instead of the one from the ancestor.

### MAF

The Minor Allele Frequency ([wiki](https://en.wikipedia.org/wiki/Minor_allele_frequency)).

### pN

The number of non-synonymous polymorphisms per non-synonymous sites in a given population.

### pS

The number of synonymous polymorphisms per synonymous sites in a given population.

### pN/pS

Similarly to the dN/dS ratio, this one estimates the variability of a gene in the human population.

* **if pN/pS < 1** : the CDS of the gene could be under negative selection in the population.

* **if pN/pS > 1** : the CDS of the gene could be under positive selection in the population.

* **if pN/pS ~ 1** : the CDS of the gene could be under neutral selection in the population.
