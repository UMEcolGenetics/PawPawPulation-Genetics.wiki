# Definition

* Linkage disequilibrium (LD), sometimes referred to as gametic phase disequilibrium, occurs when alleles of two or more loci (or genes) have a nonrandom association in a population<sup>[1](#myfootnote1)</sup>. In other words, it is when two loci are considered linked, or their inheritance is correlated, potentially influencing the evolutionary trajectory of the other locus/loci, either from their physical proximity on the chromosome or functional association. 

* LD is influenced by many factors, including selection, the rate of genetic recombination, mutation rate, genetic drift, the system of mating, population structure, and genetic linkage. As a result, the pattern of LD in a genome is a powerful signal of the population genetic processes that are structuring it [(Wikipedia)](https://en.wikipedia.org/wiki/Linkage_disequilibrium).

* Detecting the presence of LD in population genetics is important since it can help address questions related to natural selection and/or predict evolutionary long-term trends. For example, if alleles at two loci are in LD and affect reproductive fitness, then the response to selection on one locus might be influenced by the selection of the other. 

# Calculating LD

There are two methods typically used to calculate LD in population genetic studies: single-locus (pairwise) and multi-locus. Calculating single-locus LD determines the presence of LD between pairs of loci, while multi-locus LD assesses the background levels of LD within the population. Single-locus LD is central to most LD calculations, however, extending the statistics from a two-locus case to multi-locus allows for a better understanding of LD across the genome and any associations across multiple loci <sup>[1](#myfootnote1)</sup><sup>[2](#myfootnote2)</sup>.

There are valid concerns when calculating LD among populations, especially when the study system isn’t a diploid, sexual organism <sup>[1](#myfootnote1)</sup><sup>[2](#myfootnote2)</sup>, so determining when to use single-locus, multi-locus, or both LD measures can be difficult. For example, there is not a good or straightforward method to calculate LD among asexual/clonal organisms, so it has been suggested to calculate and report both single-locus and multi-locus LD <sup>[3](#myfootnote3)</sup>.

In this tutorial, we will go over two methods you can use to find both multi-locus and single-locus LD:

1. The first method will help you calculate multi-locus LD by utilizing multiple functions within the R package [_poppr_](https://github.com/grunwaldlab/poppr) <sup>[4](#myfootnote4)</sup><sup>[5](#myfootnote5)</sup>.

2. The second method introduces [Gene Pop on the Web](https://genepop.curtin.edu.au/), this web-based GUI offers many population genetic estimates such as Hardy Weinberg Exact Tests, Population Differentiation, FST and other correlations. It includes methods to generate single-locus LD calculations <sup>[6](#myfootnote6)</sup><sup>[7](#myfootnote7)</sup>. There are other ways to calculate both forms of LD (e.g., Arlequin, GENETIX, DnaSP, etc. [refer to Mueller 2004 for full list]), but these two methods I am proposing are pretty straightforward and will give you instant and reliable results. 

This tutorial will be using raw microsatellite data from Wyatt et al. (2021) downloaded from Dryad (Trapnell et al. 2021) to analyze LD among populations of pawpaws (Asimina triloba). This dataset includes two population types: wild and anthropogenic. This tutorial will be combining those population types into one massive dataset containing 82 populations composed of 20 anthropogenic and 62 wild populations. 


## Calculating multi-locus LD using R package poppr

The poppr package is an amazing tool to calculate genotypic diversity measures, genetic distances with bootstrap support, clone correction, etc. for population genetic analyses. In this tutorial, we will focus on how it can easily calculate multi-locus LD in both sexual and asexual individuals by measuring the Index of Association (Ia) and Standardized Index of Association (rbarD). Ia was originally developed by A.H.D. Brown and others to analyze population structure of wild Barley (Brown et al. 1980), and it has been used widely as a tool to detect clonal reproduction within populations. It is calculated based on the ratio of the variance of the raw number of differences between individuals and the sum of those variances over each locus. rbarD was later developed by Paul-Michael Agapow and Austin Burt who noticed that Ia increases steadily with the number of loci. Therefore, they developed rbarD as a way to standardize the results of Ia (Agapow and Burt 2001). Both measures are expected to be zero if the alleles are randomly assorted, and greater than zero if there is association between alleles (Lott et al. 2010, Moore et al. 2021).

Step 1: Ensure correct file format before importing data
Before you can start working in R, you need to import your data correctly. I uploaded my input file as a data frame with the locus ID in the first row and individual ID in the first column using Microsoft Excel 2012. Allele counts for each individual, dependent on locus, can be found in designated row with Alleles 1 and 2 separated by ‘/’ (Figure 1). I believe there are other ways you can format your Excel file, so feel free to import data as you would prefer, this method just worked best for me.
Once your file format is correct, you should then read in the data. I prefer to read in data frames as a ‘.csv’ file; however, you can import the data in whichever way you prefer. Below is an example of uploading the data as a ‘.csv’ script:

<a name="myfootnote1">[1]</a>: Slatkin M. Linkage disequilibrium--understanding the evolutionary past and mapping the medical future. Nat Rev Genet. 2008 Jun;9(6):477-85. doi: 10.1038/nrg2361. PMID: 18427557; PMCID: PMC5124487.

<a name="myfootnote2">[2]</a>: Mueller, J. C. 2004. Linkage disequilibrium for different scales and applications. Briefings in Bioinformatics 5(4):355–364. https://doi.org/10.1093/bib/5.4.355 

<a name="myfootnote3">[3]</a>: de Meeûs, T., and Balloux, F. 2004. Clonal reproduction and linkage disequilibrium in diploids: A simulation study. Infection, Genetics and Evolution 4(4):345–351. https://doi.org/10.1016/j.meegid.2004.05.002 

<a name="myfootnote4">[4]</a>: Kamvar, Z. N., Brooks, J. C., and Grünwald, N. J. 2015. Novel R tools for analysis of genome-wide population genetic data with emphasis on clonality. Frontiers in Genetics 6:208. https://doi.org/10.3389/fgene.2015.00208 

<a name="myfootnote5">[5]</a>: Kamvar, Z. N., Tabima, J. F., and Grünwald, N. J. 2014. Poppr: An R package for genetic analysis of populations with clonal, partially clonal, and/or sexual reproduction. PeerJ 2:e281. https://doi.org/10.7717/peerj.281 

<a name="myfootnote6">[6]</a>: Raymond, M., and Rousset, F. 1995. An Exact Test for Population Differentiation. Evolution 49(6):1280–1283.

<a name="myfootnote7">[7]</a>: Rousset, F. 2008. GENEPOP’007: A complete re-implementation of the GENEPOP software for Windows and Linux. Molecular Ecology Resources 8:103–106. https://doi.org/10.1111/j.1471-8286.2007.01931.x 

Agapow, P.-M., and Burt, A. 2001. Indices of multilocus linkage disequilibrium. Molecular Ecology Notes 1(1–2):101–102. https://doi.org/10.1046/j.1471-8278.2000.00014.x 
Bentley, K. E., and Mauricio, R. 2016. High degree of clonal reproduction and lack of large-scale geographic patterning mark the introduced range of the invasive vine, kudzu (Pueraria montana var. lobata), in North America. American Journal of Botany 103(8):1499–1507. https://doi.org/10.3732/ajb.1500434 
Brown, A. H. D., Feldman, M. W., and Nevo, E. 1980. Multilocus Structure of Natural Populations of Hordeum spontaneum. Genetics 96(2):523–536. https://doi.org/10.1093/genetics/96.2.523 


Lott, T. J., Frade, J. P., and Lockhart, S. R. 2010. Multilocus sequence type analysis reveals both clonality and recombination in populations of Candida glabrata bloodstream isolates from U.S. surveillance studies. Eukaryotic Cell 9(4):619–625. https://doi.org/10.1128/EC.00002-10 
Moore, E. R., Siniscalchi, C. M., and Mandel, J. R. 2021. Reevaluating Genetic Diversity and Structure of Helianthus verticillatus (Asteraceae) after the Discovery of New Populations. Castanea 86(2):196–213.

Peakall, R., and Smouse, P. E. 2006. GENALEX 6: Genetic analysis in Excel. Population genetic software for teaching and research. Molecular Ecology Notes 6(1):288–295. https://doi.org/10.1111/j.1471-8286.2005.01155.x 
Peakall, R., and Smouse, P. E. 2012. GenAlEx 6.5: genetic analysis in Excel. Population genetic software for teaching and research–an update. Bioinformatics 28(19):2537.


Trapnell, D. W., Wyatt, G. E., and Hamrick, J. L. 2021. Asimina triloba genetic data. Dryad. https://doi.org/https://doi.org/10.5061/dryad.5x69p8d3g 
Wyatt, G. E., Hamrick, J. L., and Trapnell, D. W. 2021. The role of anthropogenic dispersal in shaping the distribution and genetic composition of a widespread North American tree species. Ecology and Evolution 11(16):11515–11532. https://doi.org/10.1002/ece3.7944 
