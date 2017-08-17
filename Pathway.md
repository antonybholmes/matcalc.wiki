# Pathway

The Pathway module allows you to take a gene list and ask if it is enriched in a number of known/defined pathways. This feature is similar to the MSigDB Investigate tool provided by Gene Pattern, but it allows to load your own pathways.

## Instructions

1. Load a table containing a list of genes.
2. Select the column containing gene names.
3. Click on the **Home** tab.
4. Click on the **Pathway** button.
5. From the Pathway dialog, choose the pathways you want to investigate.
6. A summary table will be created showing you the enrichment score for each pathway and which genes from your gene list are in which pathway.

## Using your own gene sets

Loading your own gene sets into MatCalc is straightforward.

1. Create a GMT file listing all of your gene sets. For information on creating a GMT file see the Gene Pattern instructions [here](http://www.broadinstitute.org/cancer/software/genepattern/file-formats-guide).
2. Your GMT file must have the file extension .gmt. The file name excluding .gmt determines the name you will see in the Pathway dialog.
3. GZIP your GMT file and ensure it has the extension .gmt.gz. Do not use any compression algorithm (such as zip); you must use GZIP only. GZIP is open source free software and many compression utilities support reading and creating GZIP files. For more information on GZIP see [here](http://www.gzip.org/).
4. Go to the the folder containing your MatCalc instance.
5. Create the folder **res/modules/pathway/gene_sets** if it does not exist. If the folder already exists you should find a number of example .gmt.gz files in it.
6. Copy your gmt.gz file into gene_sets folder.
7. Close and restart MatCalc. When you use the Pathway tool, you should find your new set of pathways is available for use.
