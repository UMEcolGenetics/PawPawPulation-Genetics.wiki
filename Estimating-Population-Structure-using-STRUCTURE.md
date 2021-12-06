# **Introduction**

Population structure (or genetic structure) refers to differences in allele frequencies between populations, due to non-random mating between individuals. This non-random mating may be caused by inbreeding, assortative mating, and separation due to distance and geographic barriers. In these circumstances, genetic and phenotypic differences can accumulate between populations. Another consequences of population structure is reduced heterozygosity, as alleles have a higher chance to reach fixation within smaller subpopulations.

Studying population structure is important for understanding patterns of gene flow and inferring the demographic histories of populations. Once population structure for a species is known, it is possible to deduce the origins of unknown individuals and infer the presence of migration and admixture between subpopulations.

STRUCTURE is a freely available program used to investigate population structure. This includes inferring the presence of distinct populations, assigning individuals to these distinct populations, and identifying admixture between populations. It can be applied to most genetic markers, such as RFLPS, microsatellites, and SNPs. The original paper describing STRUCTURE can be found [here](https://doi.org/10.1093/genetics/155.2.945)<sup>[1](#myfootnote1)</sup>. In this tutorial, we will show you how to perform the entire STRUCTURE pipeline, from preprocessing input data, to visualizing evidence of population structure in your study species.

# **Input Data**
We will be performing our STRUCTURE analysis using a dataset of microsatellite genotypes obtained from multiple pawpaw (_Asimina triloba_) populations found across the United States. The original study that produced and analyzed this dataset can be found [here](https://doi.org/10.1002/ece3.7944)<sup>[2](#myfootnote2)</sup>.


<a name="myfootnote1">[1]</a>: Pritchard, J. K., Stephens, M., and Donnelly, P. 2000. Inference of population structure using multilocus genotype data. Genetics 155(2): 945-959. https://doi.org/10.1093/genetics/155.2.945

<a name="myfootnote2">[1]</a>: Wyatt, G. E., Hamrick, J. L., and Trapnell, D. W. 2021. The role of anthropogenic dispersal in shaping the distribution and genetic composition of a widespread North American tree species. Ecology and Evolution 11(16): 11515-11532. https://doi.org/10.1002/ece3.7944