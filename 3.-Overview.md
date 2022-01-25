This chapter provides a tour of the MetaLite main window and describes how to use the navigation and magnification tools.

# Main elements: 
- **Main viewer** – The main viewer of the image.
-	**Menu** – The menu bar lists all functions of MetaLite by categorizing them into File, Edit, Image, View, Tools, Windows, and Help. Some of the functions are locked in this version, please contact us to un-lock more details and advanced functions.
-	**Toolbar** – The toolbar contains a list of annotation and statistic functions. See next section for a quick reference list of each MetaLite toolbar icon. 
-	**Zoom slider** – The zoom slider can magnify or shrink the current view.
-	**Image slice controller** – The image slice controller appears with multiple images only, and is used to view different focal areas on a z-stack image.
-	**Thumbnail window** – The thumbnail is a navigation tool that shows complete Image.
<div style="text-align:center" markdown="1">


![](https://i.imgur.com/wzGmDDc.png)

</div>

## Main viewer 
The main viewer displays the image with a region of interest (ROI). To move the image, press right mouse button on the Main viewer, and drag the image to another ROI while the cursor turns into grasp hand.
<div style="text-align:center" markdown="1">

![](https://i.imgur.com/3LtGsXN.png)

</div>


# Channel staining
<div style="text-align:center" markdown="1">

![](https://i.imgur.com/rMNiZIL.png)

</div>

- **Staining type** – The staining style of main viewer shows, include:
  -	RGB
  -	Pseudo HE
  -	Pseudo IHC
  -	Pseudo staining



# Statistic panel
-	**Data value grid** – The form of statistic data.
-	**Data chart** – Plot the value in the data value grid.
<div style="text-align:center" markdown="1">

![](https://i.imgur.com/L1CucZ2.png)
</div>


# Menu
## Open File
-	**Open File** ```Ctrl + O``` – images that are stored on your computer.
- **Open Annotation** – Open the ".jellox" file that pre-annotated with Labels of the image. The annotations labeled by MetaLite will be saved as a ".jellox" file. When loading the image, if there is a same name ".jellox" file in the same file directory, MetaLite will automatic load the annotation file. And you can also read ".png" as annotation, it turns the non-zero pixel of png alpha channel to annotation.
<div style="text-align:center" markdown="1">

![](https://i.imgur.com/oLZlyG1.png)

</div>

## Save Annotations
-	**Save Annotation** ```Ctrl + S``` – Save the labeled annotation layer of current image to the ".jellox" file.
-	**Save Annotation As** ```Ctrl + Shift + S``` – Save the annotation to a file named alter to current Image name.
-	**Save All Annotation** ```Ctrl + Alt + Shift + S``` – Save all the annotation layers of each image at once.
-	**Export Current Annotation** – Export the current selected annotation as ".png" file.
-	**Auto save** – Switch on/off the auto Save Annotation method to period execute the Save Annotation to preserve work stage. 
<div style="text-align:center" markdown="1">

![](https://i.imgur.com/vMCD0Bv.png)


</div>

## Activate analyzer
- **Activate MetaLite Analyzer** – The statistic calculation of the MetaLite software is working into a virtual machine called "Metalite Analyzer". If the server is disconnected or unavailable, you can restart the MetaLite server manually. Once the analyzer is activate the JelloX logo will turns from black white into colorful.
<div style="text-align:center" markdown="1">


<p>
  <img src="https://i.imgur.com/Ag35FwB.png"  width="40%" />
</p>
<p>
  <img src="https://i.imgur.com/R5ha2Am.png"  width="40%" />
</p>


</div>