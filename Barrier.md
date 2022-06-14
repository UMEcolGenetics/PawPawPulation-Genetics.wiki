# **Introduction**

This tutorial covers the use of the Barrier 2.2<sup>[1](#myfootnote1)</sup> software. Barrier is a GUI software that implements the Monmonier’s maximum difference algorithm<sup>[2](#myfootnote2)</sup> to determine if there are any geographic barriers to gene flow on a given landscape. Barrier uses a genetic distance matrix (e.g., Nei's) and geographic data as input (described below). 


# **Input Data**


This tutorial will be using raw microsatellite data<sup>[3](#myfootnote3)</sup> downloaded from Dryad<sup>[4](#myfootnote4)</sup> to predict where potential geographic barriers are between populations of pawpaws (_Asimina triloba_). This dataset includes two population types: **wild** [62 populations] and **anthropogenic** [20 populations]. This tutorial will only be using the **anthropogenic** populations since no locality data was provided for the **wild** populations. The dataset containing only the **anthropogenic** populations is called '[pawpaw_AnthroData.xlsx](https://github.com/UMEcolGenetics/PawPawPulation/tree/main/Analyses/Barrier)'. 

For this tutorial, we will be using a **Nei’s unbiased genetic distance matrix** as the genetic distance matrix input. That matrix was generated using GenAlEx 6.5 <sup>[5,](#myfootnote5)</sup><sup>[6](#myfootnote6)</sup> in Microsoft Excel (2012). Click on the "Frequency-Based" tab then click "Frequency...". A pop up window should appear asking for "Allele Frequency Data Parameters":

![(Figure 1)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot1.png)

Input your data for the #Loci, #Samples, #Pops, and individual Pop. Sizes. We will be working with codominant data, so that will be marked as well under "Data Format", although that can change depending on your own study.
Next, a "Codominant Frequency Options" window will pop up. Since we only need Nei's unbiased genetic distance matrix, only that box is clicked. Afterwards, we click ok.

![(Figure 2)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot2.png)

From there, a new tab should appear called "uNeiP" which contains the genetic distance matrix we need.

![(Figure 3)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot3.png)

The **geographic data** was obtained from Table 1 in Wyatt et al. (2021)<sup>[3](#myfootnote3)</sup>. 


Both resulting matrixes will need to be changed to .txt files as input to Barrier. An example of the input data files used in this tutorial, named ‘Asimina_triloba_geo_dist.txt’ and ‘Asimina_triloba_Neis_dist.txt’, can be found [here](https://github.com/UMEcolGenetics/PawPawPulation/tree/main/Analyses/Barrier).




# **Running Barrier**

The Barrier software used to be available for download [here](https://ecoanthropologie.mnhn.fr/software/barrier.html); however, it doesn't appear to work from that site anymore anymore. Therefore, I have uploaded the software and manual for you to use [here](https://ecoanthropologie.mnhn.fr/software/barrier.html). 

**NOTE:** Some people have had issues with file format on their computers when not on others. If that is the case, please send your files to Erika Moore (ermoore3@memphis.edu) and she can test it using her version and operating system (Windows 10). It may be a relict of not downloading from the source.

Once Barrier is downloaded, you can open the GUI software. From my own experience, I have always had to "Run as Administrator". If you have issues opening the software, give that a try.

Next, you need to start a new analysis. To do that, you will you go to File -> New... -> /User/BarrierFolder/Asimina_triloba_geo_dist.txt.
The software may not show a preview of your file/data. If that happens, click around in the "Data Setup" section to find the data. Once it's found, it will look something like this:

![(Figure 4)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot4.png)

The result will show different points that are connected by lines:

![(Figure 5)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot5.png)

Next, click on Barriers -> New...-> Load matrix data... -> /User/BarrierFolder/Asimina_triloba_Neis_dist.txt.
You may have to find your data again. Once you do though, the screen will look something like this:

![(Figure 6)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot6.png)

Click ok.

Then you can designate the number of barriers and get a summary report. I did 10 possible barriers. This was my result:

![(Figure 7)](https://github.com/UMEcolGenetics/PawPawPulation/blob/main/Analyses/Barrier/Screenshots/Screenshot7.png)

The summary report ("Asimina_triloba_SummaryReport10.TXT") can be found [here](https://github.com/UMEcolGenetics/PawPawPulation/tree/main/Analyses/Barrier). The other barriers can be tested and different levels to see the order of which Barriers were found.


# **The Results**

The results of our Barrier analysis shows that the first Barrier present in the analysis is between population 6(LCN) with populations 3(CON), 10(MC1), 12(MC3), 7(LM1), 8(LM2), and 5(FHM). If placed on a map, we may be able to find natural or artificial barriers to gene flow such as mountains, rivers, cities, etc.

# **References**

<a name="myfootnote1">[1]</a>: Manni, F., Guérard, E., and Heyer, E. (2004). Geographic patterns of (genetic, morphologic, linguistic) variation: How barriers can be detected by using Monmonier’s algorithm. _Human Biol_, 76: 173–190.

<a name="myfootnote2">[2]</a>: Monmonier, M.S. (1973). Maximum-Difference barriers: An alternative numerical regionalization method. _Geogr. Analysis_, 5: 245–261.

<a name="myfootnote3">[3]</a>: Wyatt, G.E., Hamrick, J.L., and Trapnell, D.W. (2021). The role of anthropogenic dispersal in shaping the distribution and genetic composition of a widespread North American tree species. _Ecology and Evolution_, 11(16): 11515–11532. https://doi.org/10.1002/ece3.7944.

<a name="myfootnote4">[4]</a>: https://doi.org/10.5061/dryad.5x69p8d3g.

<a name="myfootnote4">[5]</a>: Peakall, R. & Smouse, P.E. (2006). GENALEX 6: genetic analysis in Excel. Population genetic software for teaching and research. _Molecular Ecology Notes_, 6: 288-295. https://doi.org/10.1111/j.1471-8286.2005.01155.x.

<a name="myfootnote4">[6]</a>: Peakall, R. & Smouse, P.E. (2012). GenAlEx 6.5: genetic analysis in Excel. Population genetic software for teaching and research--an update. _Bioinformatics_ (Oxford, England), 28(19), 2537–2539. https://doi.org/10.1093/bioinformatics/bts460.

<a name="myfootnote5">[7]</a>: RStudio Team. (2020). RStudio: Integrated Development for R. RStudio, PBC, Boston, MA. http://www.rstudio.com/.