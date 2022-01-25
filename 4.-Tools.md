# Annotation tools
| Tool | Action |Shortcut|
| :--: | ----------- |:---:|
|<font face="Segoe MDL2 Assets" size="4"></font>|**Draw**: A free-form annotation pen drawing tool that labeling the annotation area.	|D|
|<font face="Segoe MDL2 Assets" size="4"></font>|**Eraser**: A free-form annotation erasing tool that can eliminate the annotation area we don’t want.	|E|
|<font face="Segoe MDL2 Assets" size="4"></font>|**Polygon**: A polygon annotation region drawing tool.|P|
|<font face="Segoe MDL2 Assets" size="4"></font>|**Snapshot** A snapshot tool that can save selected retangle region as ```.tif``` image file.||


>Tips:
> - **Draw and Erase** – Use **Ctrl + MouseWheel** to adjust the drawing/erasing brush size. Use Shift + MouseWheel to quickly adjust the transparency of annotating brush.
> - **Polygon** – Press **Esc** to cancel selection, and press **Enter** to close the selected contour. Double click the main viewer to close the selected contour, or click to the start point.

# Statistic tools
| Tool | Action |
| :--: | ----------- |
|![](https://i.imgur.com/51fzki5.png)|**AI Analysis** can automatically annotate the cancer tissue area. <br/>We provided Fluorescence image and histopathology image inference model, and the inference process are accelerated by Cuda and Openvino hardware framework. |	
|![](https://i.imgur.com/qTBHM6B.png)|**Cell Counting** can counting objects of specific channel on fluorescent image.|	
|<font face="Segoe MDL2 Assets" size="4"></font>|**Expression** of antibody signal percentage that is covered by current annotation layer. The demo statistic method in this version is for nuclear-specific antibody percentage calculation. (If you are interested in other statistic method such as membrane-specific antibody expression, TIL calculation, please contact us for more information.)	|
|<font face="Segoe MDL2 Assets" size="4"></font>|**Export Report** function can help pathologist product pathology diagnosis report, and can attach the executed **Expression** value below the report.	|

