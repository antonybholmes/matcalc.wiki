#Overlap

The Overlap tool allows you to overlap the genomic coordinates from up to five different files to see what is common and unique to each.

## Instructions

1. Select the **Regions** tool bar and then the **N-way Overlap** button.
2. Choose up to five different files to overlap. Use the **file** button to select a file. Use the **delete** button to cancel an entry. Empty file boxes are ignored.
3. Choose whether you want a **one** way or **two** way overlap. A **one** way overlap preserves the structure of the first file you give as input and records whether the features of a second file overlap it. A **two** way overlap returns all possible intersections between two or more files.
4. Choose whether you want to see a Venn diagram of a two way overlap between two files of coordinates.
5. Choose **OK** to generate an overlap matrix. This may take a minute or two depending on the size of your matrices.

## Output

The output is a new matrix with the following columns:

1. **Overlap Region** - The region common to one or more of the files.
2. **Overlap Width** -  The width of the common region in bases.
3. **Number Of Overlaps** - How many of the files have an overlap with this region.
4. **Region** - The region from one of your files.
5. **Region Width** -  The width of the region in bases.
6. **% Overlap** - The percentage of overlap between the overlap region and this region.

Columns **4**, **5**, and **6** will be repeated for each input file.