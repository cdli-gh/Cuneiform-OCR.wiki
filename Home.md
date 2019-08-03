# Abstract

The current display system used at CDLI requires that a user reads a text to absorb visual and text information simultaneously, and to interpret the mapping between them, since image and transliteration are shown side by side (example: https://cdli.ucla.edu/P315663). Experts in cuneiform studies are usually able to discern this mapping only for their areas of expertise; non-experts and informal learners, on the other hand, have no direct means of affiliating image and annotation content.

The goal of the project involves developing a system:
1. that takes as input: cuneiform text and image to generate segments equivalent to the number of lines of transliteration. Appropriate segment indexing should enable us to further map the text and segments. 

2. detect and recognise cuneiform characters to generate transliterations directly from the image.

The following image shows the process:

<img src="https://i.imgur.com/UkovVkE.png" width="480" height="360">


Two methods were implemented:

1. traditional image processing techniques: Non learning based methods are use to find line indentation on the image and then extract the part of the tablet between two lines. This extracted part is then paired up with the corresponding line in the transliteration text.

2. machine learning method: Here we feed a model with annotated cuneiform images from which it learns to detect and classify the cuneiform characters and finds line indentations. 

Currently there is no annotated cuneiform 2d images ie; no bounding box coordinates for the characters with their class names. This can be done using various tools like [BBox label](https://github.com/puzzledqs/BBox-Label-Tool), [Yolo Mark](https://github.com/AlexeyAB/Yolo_mark), but the process is time consuming. 

Therefore to solve this issue, we generate synthetic cuneiform image with annotation. Here we try to make the synthetic images look as real as possible with respect to character-shape/orientation, lighting, reflection, tablet texture and color. The location of the characters are saved in an annotation file. With this we can start training for object detection and classification. 

# Methods

### Traditional Method

* [Line-detection using image processing techniques](https://github.com/cdli-gh/Cuneiform-OCR/wiki/Line-detection-for-Cuneiform-tablet-images-using-image-processing-techniques)

### Learning based method

* [Synthetic Cuneiform tablet image data generation](https://github.com/cdli-gh/Cuneiform-OCR/wiki/Synthetic-Image-data-generation): explanation on how we create the synthetic cuneiform image.
* [Cuneiform character and line detection](https://github.com/cdli-gh/Cuneiform-OCR/wiki/Character-Detection): overview of detection using maskrcnn.