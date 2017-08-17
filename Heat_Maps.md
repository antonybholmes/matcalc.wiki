# Heat Maps

Heat maps display the data in a matrix using relative colors. The index of each cell represents a 2D point on a Cartesian plot and the value of the cell represents the color.

Heat maps show relative colors and therefore the matrix data requires normalization. Internally the data is scaled so that it lies between 0 and 1 with 0 and 1 representing the extremes of the color map spectrum.

## Resizing

* The default heat map will occupy a space of 3200x3200 pixels or less. 
* If the number of rows or columns forces the cell size to have a width less than 20 px or a height less than 20 px, the X and Y axes will be set to be invisible respectively. This is is stop the image becoming clustered.
* Use the width and height boxes on the **Plot** tool bar to resize the heat map.
* Use the margins feature to adjust the margins.

## Normalization

The data can be optionally normalized before display. The normalization choices are:

 * None - The data is unscaled.
 * Matrix - The data is scaled so the largest value in the matrix is 1.
 * Row - Each row is scaled independently so the largest value in any row is 1. This option is commonly used for gene expression data where you are interested in how each gene behaves between phenotypes/samples.
 * Column - Each column is scaled independently so the largest value in any column is 1.

## Color Maps

A color map determines the color at each point in the heat map. A color map is a lookup reference that maps values to colors.

To change the color map, click on the **Color Map** button in the **Color Map** toolbar and choose  from one of the selected color maps or make your own.

### Creating a custom color map

1. Click on the **Color map** button and choose **More color maps...**.
2. The color map editor will load. This shows all of the color maps available, plus any custom color maps you have created.
3. Click the **New...** button.
4. The color map creator will load.
5. Give your color map a name (it is mandatory).
6. You can create a color map with 2, 3, or 5 control points governing how the colors transition between each other.
7. Once you have selected the number of control points, use the visual map at the bottom of the window to fix your colors. Click on a control point color to change it.
8. Choose how many colors you want in the color map. The more colors, the smoother the transition between colors. A default of 65 is used.
9. Click **OK**. Your color map will be created and saved for future use.
10. Back on the color map editor, your color map will be available at the end of the list of color maps.
11. You can delete the color map if you want to remove it. You cannot delete the in-built color maps, only the custom ones you create.
12. Select a color map to use and click **OK**. The heat map will update to use the new color map.

Custom color maps that you create are available in the **user.colormaps.xml** file created in the working directory of MatCalc. You can make a copy of this file and transfer it to any new installations of MatCalc you might use in the future.
