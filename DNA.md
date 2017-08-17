# DNA

The DNA module allows you to retrieve the DNA for genomic locations. Currently this supports hg19 only and is designed for human DNA as an alternative to utilities such as those provided by the UCSC Genome Browser that limit the number of queries you can run on its servers. This module is requires access to the complementary DNA web service which you must also have running.

## Installing Genomes

1. If you are not using the web module for DNA, you must install each genome manually. 
2. Genomes are available from [here](https://drive.google.com/open?id=0B8WgSmznCvPpb0swSi1IS1Noajg).
3. Download the zip for your genome and unzip it in the **res/modules/dna** directory inside your MatCalc installation folder. For example, if you download **hg19.zip** and unzip it, you should have a directory called **res/modules/dna/hg19** containing binary DNA sequences for each chromosome.
4. Start or restart MatCalc and the genome should be available within the DNA module.



## Instructions

1. Load a matrix of genomic locations. The location column should contain "location" in its name as the utility uses this to figure out which column contains the locations. Genomic locations should be written in the form **chr1:1-1000** where the chromosome must begin with the three letter **chr** prefix and positions are one based.
2. Click on the **DNA** tab.
3. Click on the **DNA** button to create a new instance of your matrix with the DNA sequence added to the table.
4. You can adjust the options using the DNA tool bar.
5. The 5' and 3' extension options allow you to extend the DNA around the locations you loaded.
6. **Reverse Complement** will reverse complement the DNA in the output table.
7. The uppercase/lowercase options determine whether the DNA is written in upper or lower case.
8. The mask option allows you to specify if you want repetitive regions in the DNA to be written differently to the sequence so you can easily see visually how reliable the DNA in a location is.