# Genes

The Genes module allows you to convert between gene ids and symbols as well as between mouse and human species.

The matching system attempts to convert ids (including gene symbols) to gene symbols as a common reference amongst different databases. Once a gene is converted, it can then be converted to a different type of output.

The matching system is case insensitive and recognizes gene symbols, RefSeq IDs, Entrez IDs, Ensembl Gene Ids, and Ensembl Transcript Ids.

Species conversion is based on the [NCBI HomoloGene](http://www.ncbi.nlm.nih.gov/homologene) database.

## Instructions

1. Load a matrix where one column contains a list of gene ids/symbols. There must be one symbol/id per cell.
2. Click on the **Genes** tab and then click **Convert**.
3. Select whether your genes (input) are from mouse or human.
4. If your list contains gene fusion names, you can optionally enable **split genes** to separate gene names containing a dash (-) and convert each sub name separately. The split mode does not convert anti-sense gene names, nor when the sub names appear to be on different chromosomes or locations as this indicates there is an error in the database and the conversion is by coincidence. Genes are not split if the full name can be matched, only in cases where the dashed name has no match.
5. Select if you want the output in terms of mouse or human.
6. Select what type of output you want. Note that if you choose RefSeq or Ensembl as outputs, the output will contain semi-colon separated lists of possible mappings for a given gene symbol.
7. Conversions (checked by default) will add a column telling you the conversion process from one id to another. This is designed so that you can see how a species conversion was done, for example whether it was by homology or required ids to be updated before conversion.


## Updating the databases

The database files are located in the **res/modules/genes** directory in the application directory. You can update these if you want to create your own id conversions. We recommend creating your own files and leaving the original files intact.

The databases must follow the same format as the supplied files, but other than that, you can modify the entries as you wish.

For more information on updating settings, see [Settings](Settings).