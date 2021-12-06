# **Introduction**

Population structure (or genetic structure) refers to differences in allele frequencies between populations, due to non-random mating between individuals. This non-random mating may be caused by inbreeding, assortative mating, and separation due to distance and geographic barriers. In these circumstances, genetic and phenotypic differences can accumulate between populations. Another consequences of population structure is reduced heterozygosity, as alleles have a higher chance to reach fixation within smaller subpopulations.

Studying population structure is important for understanding patterns of gene flow and inferring the demographic histories of populations. Once population structure for a species is known, it is possible to deduce the origins of unknown individuals and infer the presence of migration and admixture between subpopulations.

STRUCTURE is a freely available program used to investigate population structure. This includes inferring the presence of distinct populations, assigning individuals to these distinct populations, and identifying admixture between populations. It can be applied to most genetic markers, such as RFLPS, microsatellites, and SNPs. The original paper describing STRUCTURE can be found [here](https://doi.org/10.1093/genetics/155.2.945)<sup>[1](#myfootnote1)</sup>. In this tutorial, we will show you how to perform the entire STRUCTURE pipeline, from preprocessing input data, to visualizing evidence of population structure in your study species.

# **Input Data**

We will be performing our STRUCTURE analysis using a dataset of microsatellite genotypes obtained from multiple pawpaw (_Asimina triloba_) populations found across the United States. The original study that produced and analyzed this dataset can be found [here](https://doi.org/10.1002/ece3.7944)<sup>[2](#myfootnote2)</sup>. The microsatellite data is available on Dryad (https://doi.org/10.5061/dryad.5x69p8d3g).

We have converted the original data into a format that is readable by the software package GenAlEx, which provides options for population genetic analyses within Microsoft Excel. The original paper describing the latest version of GenAlEx (v6.5) can be found [here](https://doi.org/10.1093/bioinformatics/bts460)<sup>[3](#myfootnote3)</sup>. We have made this reformatted data file available for this tutorial (see **_Asimina_triloba_GenAlEx.xlsx_** in downloadable files).

One of the benefits of using GenAlEx is it ability to easily export data that is correctly formatted for input into other programs, such as STRUCTURE. This can be done by pressing the _Import-Export_ option within GenAlEx / Microsoft Excel, followed by _Export_, then _Structure_. In the Option section of the resulting pop-up window, select _Use Pop_, then press OK.

![(Figure 1)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/STRUCTURE/Screenshots/Screenshot_1.png)
![(Figure 2)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/STRUCTURE/Screenshots/Screenshot_2.png)

We have provided the resulting STRUCTURE input file for this tutorial (see **_Asimina_triloba_STRUCTURE_input.txt_** in downloadable files).

# **Running STRUCTURE**

There are two ways to run STRUCTURE – via a graphical user interface (GUI) or via command line. The GUI is more user friendly and is easier to use when including different numbers of population clusters (K) in your analysis. Thus, the GUI will be the focus of this tutorial.

Once you have downloaded and opened STRUCTURE, the first thing you will need to do is start a new project by selecting _File_, then _New Project_. The program will then ask you to name your project and specify where to put output files, and where to find the input file. In the next pop-up window, STRUCTURE will ask for more information about the input dataset. For our example pawpaw data, there are 732 individuals, ploidy is 2, there are 9 loci, and missing data is coded as -9.

![(Figure 3)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/STRUCTURE/Screenshots/Screenshot_3.png)

In the third and fourth pop-up windows, there are further questions about the format of the input file. For the example data, there is a row of marker names, data is stored in a single line for each individual, there is an ID for each individual, and the putative population of original for each individual is included. You should also select the option for _USEPOPINFO selection flag_ (this is because we welected the _Use Pop_ option when exporting from GenAlEx).

![(Figure 4)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/STRUCTURE/Screenshots/Screenshot_4.png)
![(Figure 5)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/STRUCTURE/Screenshots/Screenshot_5.png)

The next step is to create a new parameter set by selecting _Parameter Set_ then _New_. Because STRUCTURE uses a Markov Chain Monte Carlo (MCMC) approach, we need to tell STRUCTURE how many iterations of the run we want to discard as burn-in, and how may iterations we want to use after this burn-in period. For this tutorial, we will set the length of burn-in to 20,000 iterations, and the number of iterations after this burn-in to 1,000,000. Generally, using a long burn-in and then many subsequent iterations is good, but bear in mind that the greater the number of iterations, the longer STRUCTURE will take to run.

![(Figure 6)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/STRUCTURE/Screenshots/Screenshot_6.png)

Now that the input data is loaded and the parameter set has been constructed, we are ready to run STRUCTURE. This can be done by selecting _Project_, then _Start a Job_. In the pop-up window, select the parameter set you just made. Then choose the range of clusters (K) that you want STRUCTURE to fit to your data. For the tutorial, we will run STRUCTURE through Ks 1 to 10. The next step is to choose the number of times that STRUCTURE will run for each K. To reduce runtime, we will use 5 iterations for each K, but you may prefer to choose 10 or more for your own analyses.

![(Figure 7)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/STRUCTURE/Screenshots/Screenshot_7.png)

Click Start, and STRUCTURE will begin running the analyses. When running STRUCTURE with the options we selected (5 iterations for Ks from 1 to 10, with a burn-in of 20,000 iterations followed by another 1,000,000 iterations), it will take almost 24 hours for STRUCTURE to finish running.

# **Determining the true K**

Once STRUCTURE has finished, we need to identify which degree of clustering (the value of K) that best fits our data. You will find a Results folder in the directory you specific for STRUCTURE output files. Compress this Results folder into a .zip file. We have provided a compressed Results file for you (see **_Asimina_triloba_STRUCTURE_Results.zip_** in downloadable files). This .zip file will be used as input for a web-based program known as STRUCTURE HARVESTER.

STRUCTURE HARVESTER provides an easy way to visualize likelihood values across multiple values of K to find the number of genetic groups that best fit the data. The original paper describing STRUCTURE HARVESTER can be found [here](https://doi.org/10.1007/s12686-011-9548-7)<sup>[4](#myfootnote4)</sup>.

Interpreting the results of STRUCTURE to identify the correct value for K is not straightforward. Simply looking for the model with the best log probability does not lead to a correct estimation of K. Instead, a statistic known as ΔK, which is based on the rate of change in log probability between successive values of K, can be used to more accurately infer the correct number of genetic groups. Using ΔK is known as the Evanno method, after the first author of the paper that originally described it (found [here](https://doi.org/10.1111/j.1365-294X.2005.02553.x)<sup>[5](#myfootnote5)</sup>).

STRUCTURE HARVESTER plots ΔK, allowing us to choose the K that maximizes this values. In our example, K=2 fits the data best.

![(Figure 8)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/STRUCTURE/Screenshots/Screenshot_8.png)

Now that we have identified K=2 as the value that best fits our data, we can download the results pertaining to K=2 from the STRUCTURE HARVESTER webpage.

![(Figure 9)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/STRUCTURE/Screenshots/Screenshot_9.png)

We have provided example outputs from STRUCTURE HARVESTER for this tutorial (see **_K2.indfile_** and **_K2.popfile_** in downloadable files).

# **Cluster matching using CLUMPP**

Before we can visualize the genetic clustering using the best-fitting K value, there is an additional step of processing. Between different iterations of a given K value in STRUCTURE, the clusters may be labeled differently. For example, with K=2, one cluster may be labeled as Cluster 1 in the first iteration, but then be considered as Cluster 2 in the next run.

CLUMPP is a program used to align multiple replicate analyses of the same data. It then assigns a membership coefficient to each individual based on the results of each replicate analysis. This membership coefficient can be interpreted as the probability of membership to a given cluster, or as the fraction of the genome with membership to a cluster. The original paper describing CLUMPP can be found [here](https://doi.org/10.1093/bioinformatics/btm233)<sup>[6](#myfootnote6)</sup>).


<a name="myfootnote1">[1]</a>: Pritchard, J. K., Stephens, M., and Donnelly, P. 2000. Inference of population structure using multilocus genotype data. _Genetics_ 155(2): 945-959. https://doi.org/10.1093/genetics/155.2.945

<a name="myfootnote2">[2]</a>: Wyatt, G. E., Hamrick, J. L., and Trapnell, D. W. 2021. The role of anthropogenic dispersal in shaping the distribution and genetic composition of a widespread North American tree species. _Ecology and Evolution_ 11(16): 11515-11532. https://doi.org/10.1002/ece3.7944

<a name="myfootnote3">[3]</a>: Peakall, R., and Smouse, P. E. 2012. GenAlEx 6.5: genetic analysis in Excel. Population genetic software for teaching and research—an update. _Bioinformatics_ 28(19): 2537-2539. https://doi.org/10.1093/bioinformatics/bts460

<a name="myfootnote4">[4]</a>: Earl, D. A., and vonHoldt, B. M. 2012. STRUCTURE HARVESTER: a website and program for visualizing STRUCTURE output and implementing the Evanno method. _Conservation Genetics Resources_ 4: 359-361. https://doi.org/10.1007/s12686-011-9548-7

<a name="myfootnote5">[5]</a>: Evanno, G., Regnaut, S., and Goudet, J. 2005. Detecting the number of clusters of individuals using the software STRUCTURE: a simulation study. _Molecular Ecology_ 14(8): 2611-2620. https://doi.org/10.1111/j.1365-294X.2005.02553.x

<a name="myfootnote6">[6]</a>: Jakobsson, M., and Rosenberg, N. A. 2007. CLUMPP: a cluster matching and permutation program for dealing with label switching and multimodality in analysis of population structure. _Bioinformatics_ 14(8): 2611-2620. https://doi.org/10.1093/bioinformatics/btm233