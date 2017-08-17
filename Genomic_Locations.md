# Genomic Locations

MatCalc supports genomic coordinates in two formats.

1. Each file must contain a header row.
2. Genomic coordinates should appear at the beginning of the file.
3. The first column can contain coordinates of the form **chr1:1000000-1100000**. These are 1 based genomic positions giving the **chromosome**, **start**, and **end** of the region.
4. Alternatively the first column can contain a chromosome, the second column a start position and the third column an end position.
5. The short form (chr1:1000000-1100000) is tested for first. Columns are tested sequentially. If a column is found containing coordinates in this form, the genomic tools will use that column and ignore any subsequent genomic coordinates in the file.