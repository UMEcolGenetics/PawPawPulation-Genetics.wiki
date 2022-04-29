# **Introduction**

This tutorial covers the use of the Barrier 2.2<sup>[1](#myfootnote1)</sup> software. Barrier is a GUI software that implements the Monmonier’s maximum difference algorithm<sup>[2](#myfootnote2)</sup> to determine if there are any geographic barriers to gene flow on a given landscape. Barrier uses a genetic distance matrix (e.g., Nei's) and geographic data as input (described below). 


# **Input Data**


This tutorial will be using raw microsatellite data<sup>[3](#myfootnote3)</sup> downloaded from Dryad<sup>[4](#myfootnote4)</sup> to predict where potential geographic barriers are between populations of pawpaws (_Asimina triloba_). This dataset includes two population types: **wild** [62 populations] and **anthropogenic** [20 populations]. This tutorial will only be using the **wild** populations since anthropogenic may ___. The dataset containing only the **wild** populations is called '[pawpaw_WildData.xlsx](https://github.com/UMEcolGenetics/PawPawPulation/tree/main/Analyses/Barrier)'. 

For this tutorial, we will be using a **Nei’s unbiased genetic distance matrix** as the genetic distance matrix input. That matrix was generated using GenAlEx 6.5 <sup>[5,](#myfootnote5)</sup><sup>[6](#myfootnote6)</sup> in Microsoft Excel (2012). Click on the "Frequency-Based" tab then click "Frequency...". A pop up window should appear asking for "Allele Frequency Data Parameters":

![(Figure 1)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot1.png)

Input your data for the #Loci, #Samples, #Pops, and individual Pop. Sizes. We will be working with codominant data, so that will be marked as well under "Data Format", although that can change depending on your own study.
Next, a "Codominant Frequency Options" window will pop up. Since we only need Nei's unbiased genetic distance matrix, only that box is clicked. Afterwards, we click ok.

![(Figure 2)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot2.png)

From there, a new tab should appear called "uNeiP" which contains the genetic distance matrix we need.

![(Figure 3)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot3.png)

The **geographic data** was obtained from Dryad<sup>[4](#myfootnote4)</sup>. 

calculated using a custom script in R-Studio<sup>[7](#myfootnote7)</sup> that can be found [here](https://github.com/UMEcolGenetics/PawPawPulation/tree/main/Analyses/Barrier) called "Geographic_distance_matrix_pawpaw.R".
The distances were calculated in kilometers (km), although it can easily be changed to miles if desired. You can use latitude/longitude or x/y data for you geographic coordinates. We will be using x/y data to accommodate the curvature of the Earth since the populations are a little more widespread.

Both resulting matrixes will need to be changed to .txt files as input to Barrier. An example of the input data files used in this tutorial, named ‘___’ and ‘___’, can be found [here](https://github.com/UMEcolGenetics/PawPawPulation/tree/main/Analyses/LD).




# **Running Barrier**

The Barrier software used to be available for download [here](https://ecoanthropologie.mnhn.fr/software/barrier.html); however, it doesn't appear to work from that site anymore anymore. Therefore, I have uploaded the software and manual for you to use [here](https://ecoanthropologie.mnhn.fr/software/barrier.html).

On the left side of the interface, there are several different options to choose from. Since we are working with microsatellite data, we need to deseect the _I.A.M._ mutation model and selection the _T.P.M._ mutation model. Keep the _S.M.M._ mutation model selected. We also need to set the _variance for TPM_ to 12 and set the _proportion of SMM in TPM (%)_ to 95. Keep the _iterations_ at 1000. Deselect the _standardized differences test_ because we are working with only 9 loci, and keep the _signs test_, the _Wilcoxon sign rank test_, and the _mode-shift_ selected.

![(Figure 1)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Bottleneck/Screenshots/Screenshot_1.png)

Lastly, upload the data file that was exported from GenAlEx (we have provided an example file - see **_Pawpaw_Data_**), and click _GO!_.

When the software has finished running, you can save the results as a text file or you can view a summary table of the results by selecting _summary_.

![(Figure 2)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Bottleneck/Screenshots/Screenshot_2.png)

# **The Results**

The results of our analyses are summarized in the **_BOTTLENECK_Results_Table.xlsx_** file.

The sign test revealed significant values (p < 0.05) for the CKW, MWR, PWP, and WES populations under the SMM mutation model and revealed significant values for the CKW, MWR, and SHO populations under the TPM mutation model, which indicates a heterozygosity excess in these populations.

The one-tailed Wilcoxon sign rank test (Wilcoxon-1T) revealed significant values for the BLU and LL2 populations under both the SMM and TPM mutation models, indicating heterozygosity excess. The two-tailed Wilcoxon sign rank test (Wilcoxon-2T) revealed significant values for the BLU, CKW, and MWR populations under both the SMM and the TPM mutation models.

Finally, the software identified a mode-shift in the BCB, BLU, CCC, DRP, KAN, LL2, RL, SUS, WSL, FHM, LM1, and MC1 populations. These mode-shifts are deviation from mutation-drift equilibrium and indicate recent bottlenecks.

# **References**

<a name="myfootnote1">[1]</a>: Manni, F., E. Guérard, and E. Heyer. 2004. Geographic patterns of (genetic, morphologic, linguistic) variation: How barriers can be detected by using Monmonier’s algorithm. Human Biol. 76: 173–190.

<a name="myfootnote2">[2]</a>: Monmonier, M.S. 1973. Maximum-Difference barriers: An alternative numerical regionalization method. Geogr. Analysis 5:245–261.

<a name="myfootnote3">[3]</a>: Wyatt, G. E., Hamrick, J. L., and Trapnell, D. W. 2021. The role of anthropogenic dispersal in shaping the distribution and genetic composition of a widespread North American tree species. Ecology and Evolution 11(16):11515–11532. https://doi.org/10.1002/ece3.7944

<a name="myfootnote4">[4]</a>: https://doi.org/10.5061/dryad.5x69p8d3g

<a name="myfootnote4">[5]</a>: Peakall, R. and P.E. Smouse. 2006. GenAlEx 6: Genetic analysis in Excel. Population genetic software for teaching and research. Molec. Ecol. Notes 6:288–295.

<a name="myfootnote4">[6]</a>: Peakall, R. and P.E. Smouse. 2012. GenAlEx 6.5: Genetic analysis in Excel. Population genetic software for teaching and research–an update. Bioinformatics 28:2537.

<a name="myfootnote5">[7]</a>: RStudio Team. 2020. RStudio: Integrated Development for R. RStudio, PBC, Boston, MA URL http://www.rstudio.com/.


<a name="myfootnote6">[8]</a>:
<a name="myfootnote7">[9]</a>: