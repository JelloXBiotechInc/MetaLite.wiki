We use pre-train AI model to predict tumor region. Once you press the AI analysis button, it will create a new annotation layer and label the tumor region on the layer.


> **Constrain:** For some higher version compatibility of cuda and hardware affinity, the GPU higher then RTX 30 Series are unavailable to execute AI model inference.


# Fluorescence model
This model was trained on our fluorescence breast tumor image, and staining nuclear with red channel, membrane with green channel.
<div style="text-align:center" markdown="1">

![](https://i.imgur.com/DdIc9aU.jpg)
</div>

# Histopathology model
This model was trained on camelyon breast lymph node image.
<div style="text-align:center" markdown="1">

![](https://i.imgur.com/tsb8pJh.jpg)
</div>


> **Notice:** This version for inference 5000x5000 image on AMD Ryzen 5 3600X Six-Core Processor computer will take about 30-40 seconds. It could be accelerated by Nvidia GeForce RTX 2080Ti 11GB GPU to 3-4 seconds.  And the Histopathology image model are running on openvino framework, it's only supported intel CUP hardware.
