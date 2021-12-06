# **Introduction**

Population structure (or genetic structure) refers to differences in allele frequencies between populations, due to non-random mating between individuals. This non-random mating may be caused by inbreeding, assortative mating, and separation due to distance and geographic barriers. In these circumstances, genetic and phenotypic differences can accumulate between populations. Another consequences of population structure is reduced heterozygosity, as alleles have a higher chance to reach fixation within smaller subpopulations.

Studying population structure is important for understanding patterns of gene flow and inferring the demographic histories of populations. Once population structure for a species is known, it is possible to deduce the origins of unknown individuals and infer the presence of migration and admixture between subpopulations.

STRUCTURE is a freely available program used to investigate population structure. This includes inferring the presence of distinct populations, assigning individuals to these distinct populations, and identifying admixture between populations. It can be applied to most genetic markers, such as RFLPS, microsatellites, and SNPs. The original paper describing STRUCTURE can be found [here](https://doi.org/10.1093/genetics/155.2.945)<sup>[1](#myfootnote1)</sup>. In this tutorial, we will show you how to perform the entire STRUCTURE pipeline, from preprocessing input data, to visualizing evidence of population structure in your study species.

# **Input Data**
We will be performing our STRUCTURE analysis using a dataset of microsatellite genotypes obtained from multiple pawpaw (_Asimina triloba_) populations found across the United States. The original study that produced and analyzed this dataset can be found [here](https://doi.org/10.1002/ece3.7944)<sup>[2](#myfootnote2)</sup>. The microsatellite data is available on Dryad (https://doi.org/10.5061/dryad.5x69p8d3g).

We have converted the original data into a format that is readable by the software package GenAlEx, which provides options for population genetic analyses within Microsoft Excel. The original paper describing the latest version of GenAlEx (v6.5) can be found [here](https://doi.org/10.1093/bioinformatics/bts460)<sup>[3](#myfootnote3)</sup>. We have made this reformatted data file available for this tutorial (see **_Asimina_triloba_GenAlEx.xlsx_** in downloadable files).

One of the benefits of using GenAlEx is it ability to easily export data that is correctly formatted for input into other programs, such as STRUCTURE. This can be done by pressing the _Import-Export_ option within GenAlEx / Microsoft Excel, followed by _Export_, then _Structure_. In the Option section of the resulting pop-up window, select _Use Pop_, then press OK.


<a name="myfootnote1">[1]</a>: Pritchard, J. K., Stephens, M., and Donnelly, P. 2000. Inference of population structure using multilocus genotype data. Genetics 155(2): 945-959. https://doi.org/10.1093/genetics/155.2.945

<a name="myfootnote2">[2]</a>: Wyatt, G. E., Hamrick, J. L., and Trapnell, D. W. 2021. The role of anthropogenic dispersal in shaping the distribution and genetic composition of a widespread North American tree species. Ecology and Evolution 11(16): 11515-11532. https://doi.org/10.1002/ece3.7944

<a name="myfootnote3">[3]</a>: Peakall, R., and Smouse, P. E. 2012. GenAlEx 6.5: genetic analysis in Excel. Population genetic software for teaching and research—an update. Bioinformatics 28(19): 2537-2539. https://doi.org/10.1093/bioinformatics/bts460