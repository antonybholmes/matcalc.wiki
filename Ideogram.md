# Ideogram

Ideograms can pictorially show the regions of copy number loss or gain across chromosomes.

Ideograms are displayed as cytoband diagrams with the gains displayed above the cytobands and the losses below.

The ideogram module will stack and sort features by size so that the largest always appear closest to the
cytobands diagram.

## Instructions.

1. Load a table of copy number losses and gains. Your table must contain the following columns with the following names: **id**, **chr**, **start**, **end**, **mean**. The columns can appear in any order, but must be named correctly. The chromosome must be written in the form **chr1**, the start and end are one based and the mean should be the log2 copy number loss or gain.
2. Click on the **Home** tool bar tab and then the **Ideogram** button.
3. Choose the genome your coordinates are on. Currently there is support for **hg18**, **hg19**, and mm10**.
4. Choose the colors for the losses and gains.
5. Choose **OK** and the ideogram will be generated. There may be a short delay before the ideogram is generated based on its complexity. This is normal and the user interface of MatCalc will become disabled whilst the plot is being generated. Once the diagram loads, MatCalc will become usable again.