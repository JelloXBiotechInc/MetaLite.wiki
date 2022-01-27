# Annotation tools
| Tool | Action |Shortcut|
| :--: | ----------- |:---:|
|<img src="https://i.imgur.com/LHSXwV9.png"  width="20" />|**Draw**: A free-form annotation pen drawing tool that labeling the annotation area.	|D|
|<img src="https://i.imgur.com/cFYQTb4.png"  width="20" />|**Eraser**: A free-form annotation erasing tool that can eliminate the annotation area we don’t want.	|E|
|<img src="https://i.imgur.com/nvPBhE7.png"  width="20" />|**Polygon**: A polygon annotation region drawing tool.|P|
|<img src="https://i.imgur.com/vxc9Hxd.png"  width="20" />|**Snapshot** A snapshot tool that can save selected retangle region as ```.tif``` image file.||

>Tips:
> - **Draw and Erase** – Use **Ctrl + MouseWheel** to adjust the drawing/erasing brush size. Use Shift + MouseWheel to quickly adjust the transparency of annotating brush.
> - **Polygon** – Press **Esc** to cancel selection, and press **Enter** to close the selected contour. Double click the main viewer to close the selected contour, or click to the start point.

# Statistic tools
| Tool | Action |
| :--: | ----------- |
|<img src="https://i.imgur.com/CCVirBW.png"  width="20" />|**AI Analysis** can automatically annotate the cancer tissue area. <br/>We provided Fluorescence image and histopathology image inference model, and the inference process are accelerated by Cuda and Openvino hardware framework. |	
|<img src="https://i.imgur.com/4t6fikf.png"  width="20" />|**Cell Counting** can counting objects of specific channel on fluorescent image.|	
|<img src="https://i.imgur.com/jQTd3A0.png"  width="20" />|**Expression** of antibody signal percentage that is covered by current annotation layer. The demo statistic method in this version is for nuclear-specific antibody percentage calculation. (If you are interested in other statistic method such as membrane-specific antibody expression, TIL calculation, please contact us for more information.)	|
|<img src="https://i.imgur.com/f2RuVge.png"  width="20" />|**Export Report** function can help pathologist product pathology diagnosis report, and can attach the executed **Expression** value below the report.	|

