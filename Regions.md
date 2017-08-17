# Regions

The regions toolbox is a selection of tools for analyzing genomic regions.

Files must have a header and should be opened with zero annotation columns.

## Overlap

Overlap will take a list of genomic coordinates in one file and overlap a list of coordinates in another so you can quickly see if regions overlap.

1. Open a coordinates file. For information on a coordinates file, see [Genomic Locations](Genomic_Locations).
2. Click on the **Overlap** button.
3. When prompted, select a second coordinates file.
4. Choose the type of overlap you want.
5. A one way overlap will maintain the structure of the first file and tell you what from the second overlaps it.
6. A two way overlap will list all overlapping regions between the two files. The structure of this file may be different to the first file.
7. You can optionally display a Venn diagram of the overlapping two way regions.

## Closest

Overlap will take a list of genomic coordinates in one file and tell you the closest genomic coordinate from another file.

1. Open a coordinates file. For information on a coordinates file, see [Genomic Locations](Genomic_Locations).
2. Click on the **Closest** button.
3. When prompted, select a second coordinates file.
4. A new version of the first file will be generated listing the closest feature from the second file.

## Stitch

Stitch can combine genomic regions together in automated way.

1. Open a coordinates file. For information on a coordinates file, see [Genomic Locations](Genomic_Locations).
2. Click on the **Stitch** button.
3. Specify the maximum distance between locations. Locations closer than this maximum will be merged into a new larger region.
4. Optionally specify that regions spanning the TSS region of a gene should not be stitched.

## Extend

Extend can simply extend genomic locations.

1. Open a coordinates file. For information on a coordinates file, see [Genomic Locations](Genomic_Locations).
2. Click on the **Extend** button.
3. Specify the maximum distance between locations. Locations closer than this maximum will be merged into a new larger region.
4. Optionally specify that regions spanning the TSS region of a gene should not be stitched.

## Genes

Genes is designed to tell you if a gene is overlapping a genomic region or which is the closest gene.

1. Open a coordinates file. For information on a coordinates file, see [Genomic Locations](Genomic_Locations).
2. Click on the **Genes** button.
3. Specify a promoter region which will indicate if the region is within a gene promoter.
4. Optionally specify if you want to see overlapping genes and/or the 1st to the 5th closest gene.
