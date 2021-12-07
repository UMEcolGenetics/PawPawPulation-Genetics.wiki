# **Introduction**

This tutorial covers the use of he BOTTLENECK program. BOTTLENECK utilizes three mutation models, three statistical analyses, and a "mode-shift" function to identify recently bottlenecked populations<sup>[1](#myfootnote1)</sup>. Of the three mutation models, only the stepwise mutation model (SMM) and the two-phase mutation model (TPM) were run in this tutorial as they are best used with microsatellite data, while the infinite alleles model (IAM) is recommended for use with allozyme data<sup>[1](#myfootnote1)</sup><sup>[2](#myfootnote2)</sup><sup>[3](#myfootnote3)</sup>. Additionally, the sign test and the Wilcoxon sign rank test were the only two statistical analyses performed in this tutorial as they are better suited for analyzing fewer than 10 loci<sup>[1](#myfootnote1)</sup>. The other statistical analysis, the standardized differences test, was not performed as it is not recommended for use with fewer than 20 loci<sup>[1](#myfootnote1)</sup><sup>[4](#myfootnote4)</sup>. The "mode-shift" function indicates if there is deviation from the mutation-drift equilibrium, indicating a recently bottlenecked population<sup>[5](#myfootnote5)</sup>. Lastly, the software could not analyze all of the populations as populations with under 10 individuals can lead to errors in the program. As such, any population that contained less than 5 individuals, in addition to the POC population, were removed from the analysis.






<a name="myfootnote1">[1]</a>: Piry, S., Luikart, G., and Cornuet, J. -M. 1999. BOTTLENECK: a computer program for detecting recent reductions in the effective population size using allele frequency data. _Journal of Heredity_ 90(4): 502-503. https://doi.org/10.1093/jhered/90.4.502

<a name="myfootnote2">[2]</a>: Luikart, G., and Cornuet, J. -M. 1998. Empirical evaluation of a test for identifying recently bottlenecked populations from allele frequency data. _Conservation Biology_ 12(1): 228-237. https://www.jstor.org/stable/2387479

<a name="myfootnote3">[3]</a>: Putman, A. I., and Carbone, I. 2014. Challenges in analysis and interpretation of microsatellite data for population genetic studies. _Ecology and Evolution_ 4(22): 4399-4428. https://doi.org/10.1002/ece3.1305

<a name="myfootnote4">[4]</a>: Cornuet, J. -M, and Luikart, G. 1996. Description and power analysis of two tests for detecting recent population bottlenecks from allele frequency data. _Genetics_ 144(4): 2001-2014. https://doi.org/10.1093/genetics/144.4.2001

<a name="myfootnote5">[5]</a>: Luikart, G., Allendorf, F. W., Cornuet, J. -M., and Sherwin, W. B. 1998. Distortion of allele frequency distributions provides a test for recent population bottlenecks. _Journal of Heredity_ 89(3): 238-247. https://doi.org/10.1093/jhered/89.3.238