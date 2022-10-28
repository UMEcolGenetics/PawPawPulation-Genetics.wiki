# **What is expected heterozygosity?**

Expected Heterozygosity (H<sub>e</sub> or H<sub>exp</sub>) is a very important statistic for population genetic analyses which describes the number of heterozygous genotypes that would be expected to be observed under Hardy-Weinberg equilibrium <sup>[1](#myfootnote1)</sup>. This statistic is used to calculate the gene diversity of a locus and is the probability that a pair of alleles from a population at random are different. H<sub>e</sub> is computed as _H<sub>e</sub> = 2pq_ in a two-allele system, with p and q representing the frequencies of each of the two alleles at a locus. 

For systems with more than two alleles at a locus, this measure can be determined by:

![(Figure 1)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Expected%20Heterozygosity/wiki_images/Picture1.png)


Where _p<sub>i</sub>_ is the frequency of the _i<sup>th</sup>_ of _k_ alleles. Here, _p<sub>1</sub>_, _p<sub>2</sub>_, _p<sub>3</sub>_, etc. may correspond to what you would normally think of as _p_, _q_, _r_, _s_ etc.

To calculated gene diversity over several loci, the following formula may be used:

![(Figure 2)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Expected%20Heterozygosity/wiki_images/Picture2.png)

where the first summation is for the _l<sup>th</sup>_ of _m_ loci<sup>[1](#myfootnote1)</sup>.


When interpreting and comparing observed values for heterozygosity to calculated values for H<sub>e</sub>, it is important to recall that for a population to be in Hardy-Weinberg equilibrium, the following assumptions are made: <sup>[2,](#myfootnote2)</sup><sup>[3](#myfootnote3)</sup>
1. no mutation
2. no migration
3. no selection
4. random mating
5. infinite population size

Genotype frequencies are expected to remain constant and the population is said to be at Hardy–Weinberg equilibrium when after a generation of random mating there is no change in the values of p<sup>2</sup>, 2pq, and q<sup>2</sup>. When one of the above assumptions is violated, deviations from Hardy–Weinberg equilibrium will be observed<sup>[2,](#myfootnote2)</sup><sup>[3](#myfootnote3)</sup>. 


# **Calculating H<sub>e</sub> using Genepop On The Web**

One option for calculating H<sub>e</sub> is using the software Genepop On The Web<sup>[4,](#myfootnote4)</sup><sup>[5](#myfootnote5)</sup>, which can be accessed at https://genepop.curtin.edu.au/.

In order to utilize this software, your data must be in text file format (.txt), which can be done if needed via the GenAlEx plugin for excel<sup>[6,](#myfootnote6)</sup><sup>[7](#myfootnote7)</sup>. GenAlEx offers the option to export your data in a number of different file formats, and selecting the option for Genepop will convert your data file to text file format. 

Once your data is properly formatted (e.g., [genepop.txt](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Expected%20Heterozygosity/genepop.txt)), follow the link above to the Genepop website. In order to calculate He, you will select option 5: Allele frequencies, etc. Be sure to select the appropriate ploidy level for your data set, which in the case of our sample dataset would be diploid. 

![(Figure 3)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Expected%20Heterozygosity/wiki_images/OptionSelectGenepop.png)

Next, you must select how you would like to receive your results. I recommend selecting to have them emailed, as this provides you with a copy of your results for later reference. 

![(Figure 4)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Expected%20Heterozygosity/wiki_images/OutputFormatGenepop.png)

Finally, you must choose your datafile and select “Submit data”. 

![(Figure 5)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Expected%20Heterozygosity/wiki_images/FileSelectionGenepop.png)


**Note:** This option on Genepop also calculates additional statistics, such as allele frequencies and F<sub>IS</sub>. 


# **Interpreting results**

Once you have submitted your data, Genepop will return a file with results calculated by population and locus. This will be done for each of the populations and loci in your data file in the order they appear in your submitted file. The below data is calculated for population BCB at locus 108, and shows that this subpopulation has an excess of heterozygotes at this locus compared to what would be expected if this population was in HWE. 

![(Figure 6)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Expected%20Heterozygosity/wiki_images/ExpHetatLocus108.png)



# **References**

<a name="myfootnote1">[1]</a>: Nei M. (1973). Analysis of gene diversity in subdivided populations. _Proc. Natl. Acad. Sci. USA_, 70: 3321–3323.

<a name="myfootnote2">[2]</a>: Hardy, G. H. (1908). Mendelian Proportions in a Mixed Population. _Science_, 28(706): 49–50.

<a name="myfootnote3">[3]</a>: Weinberg, W. (1908). Über den Nachweis der Vererbung beim Menschen. _Jahreshefte des Vereins für vaterländische Naturkunde in Württemberg_, 64: 368–382.

<a name="myfootnote4">[4]</a>: Raymond M. & Rousset F. (1995). GENEPOP (version 1.2): population genetics software for exact tests and ecumenicism. _J. Heredity_, 86: 248-249.

<a name="myfootnote5">[5]</a>: Rousset, F. (2008). Genepop'007: a complete reimplementation of the Genepop software for Windows and Linux. _Mol. Ecol. Resources_, 8: 103-106.

<a name="myfootnote6">[6]</a>: Peakall, R. & Smouse, P.E. (2006). GENALEX 6: genetic analysis in Excel. Population genetic software for teaching and research. _Molecular Ecology Notes_, 6: 288-295. https://doi.org/10.1111/j.1471-8286.2005.01155.x.

<a name="myfootnote7">[7]</a>: Peakall, R. & Smouse, P.E. (2012). GenAlEx 6.5: genetic analysis in Excel. Population genetic software for teaching and research--an update. _Bioinformatics_ (Oxford, England), 28(19), 2537–2539. https://doi.org/10.1093/bioinformatics/bts460.







# **Additional Resources**

Nei M. & Roychoudhury A.K. (1974). Sampling variances of heterozygosity and genetic distance. _Genetics_, 76: 379–390.