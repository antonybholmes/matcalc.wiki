# Data extraction

If you have matrix containing a mixture of columns with some columns containing text and some containing numbers, the Data extraction module can try to extract just the numbers or just the text and create a new matrix.

## Extracting numerical values

1. Click on the **Data** tab and then click the **Extract** button in the **Tools** section.
2. Choose *Numerical**.
3. The first row of the matrix is used to determine which columns contain numbers. Only those columns will be keep. The rows of the first column containing numbers are searched for numbers. Only those containing numbers are kept.
4. A new numerical matrix is created from the rows and columns containing numbers in the original matrix.
5. This tool works best when columns contain one data type, either numbers or text.

## Extracting text values

1. Click on the **Data** tab and then click the **Extract** button in the **Tools** section.
2. Choose *Text**.
3. The first row of the matrix is used to determine which columns contain text. Only those columns will be keep. The rows of the first column containing text are searched for text. Only those containing text are kept.
4. A new text matrix is created from the rows and columns containing text in the original matrix.
5. This tool works best when columns contain one data type, either numbers or text.