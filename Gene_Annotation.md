# Gene Annotation

The Gene Annotation module allows you to annotate genomic regions with overlapping and closest genes. Annotation databases for human hg18 and hg19 and mouse mm10 are provided, but custom databases maybe added.

## Instructions

1. Load a matrix with genomic coordinates in it. Ensure that either the first column contains genomic coordinates of the form **chr1:1000-10000** or that the first three columns contain the **chromosome**, **start**, and **end** coordinates respectively.
2. Click on the **Regions** tool bar tab and click the **Genes** button in the **Annotation** section.
3. Select the genomes you want to annotate with.
4. Define a promoter region if desired. This can be used to classify if your genomic regions/peaks are in the promoter region of any genes.
5. Select if you want to see overlapping genes.
6. Select if you want to see closest genes. You can easily choose to see the first, second or third closest genes or else enter your own list. Custom closest genes must be entered as a comma separated list. You may enter individual numbers (e.g. **1,2,3,4**), or else a range (e.g. **4-6**) for multiple consecutive indices. You can mix and match between individual and ranges, for example **1,2,10-20** will give you the first, second and 10th to 20th closest genes.
7. Select **OK** to annotate your regions. Please note that there may be a short pause whilst the databases are loaded before you see your results.

## Custom databases

* Custom databases can be added by creating tab delimited tables and placing in the **res/modules/regions/annotation/genomes** directory in the main application folder. We recommend putting your files in folders to reflect where they came from as the directory structure is used to create the
genome tree when selecting genomes.
* Database files must be compressed with **gzip** and have the **.gz** file extension.

### File format

The database must contain the following columns:

1. **Id** - must be a unique id such as a RefSeq id.
2. **Chromosome**
3. **Strand** - either **+** or **-**.
4. **Start** - one based start coordinate.
5. **End** - one based end coordinate.
6. **Exon Count** - The number of exons in the gene.
7. **Exon Starts** - a semi-colon separated list of one-based start coordinates (e.g. **1000;2000;3000**.)
8. **Exon Ends** - a semi-colon separated list of one-based end coordinates.
9. **Gene Ids** - Columns 9 and above are interpreted as gene ids. We recommend have at least a **Symbol** column containing gene symbols, but you can optionally have as many ids as you want, for example **RefSeq** ids, **Entrez Ids**, **Ensembl Ids** etc.

The provided databases can be used as a reference and template for creating your own databases.
Database files can have any name so long as they end with **.gz**.



