# Line Detection for Cuneiform tablet images

This algorithm identifies the lines of cuneiform script in a cuneiform tablet.

#### Table of Contents  
[HED](#hED)  
[Pipeline](#pipeline)  
[Operations](#operations)  


# HED (Holistically-Nested Edge Detection)[[1]](https://arxiv.org/pdf/1612.02103v2.pdf)

This an edge detection system which performs image-to-image prediction (we get an output immediately) by means of a deep learning model that leverages fully convolutional neural networks and deeply-supervised nets. 

It attempts to address the limitations of the Canny edge detector through an end-to-end deep neural network. 
Since the Canny edge detector only focuses on local changes and it has no semantic understanding(understanding the content of the image), it has limited accuracy. Semantic understanding is important for edge detection so as to identify the borders and edges of the objects in the image, learning based methods (machine learning, deep learning) are better suited for this.

HED uses a pre-trained trimmed VGG-like convolutional neural network with two modifications: 
* Side output layer is connected to the last convolutional layer in each stage
* 5th pooling layer and fully connected layers are removed to significantly reduce the memory/time cost during training and testing

HED makes use of the side outputs of intermediate layers. The output of earlier layers is called side output and the output of all 5 convolutional layers is fused to generate the final predictions. Since the feature maps generated at each layer is of different size, it’s effectively looking at the image at different scales.[[2]](https://cv-tricks.com/opencv-dnn/edge-detection-hed/)

This network accepts an rgb image (480_w x 320_h) as input an outputs an edge map.

# Pipeline

<img src="https://i.imgur.com/eFYVYHu.png" alt="Pipeline" width="1816.15" />

<img src="https://i.imgur.com/9Gds4A3.jpg" alt="Input image" width="142.857" height="286.785"/>
<img src="https://i.imgur.com/nK75d27.png" alt="HED image" width="160" height="240"/>
<img src="https://i.imgur.com/oTO3fjl.png" alt="Binarized image" width="160" height="240"/>
<img src="https://i.imgur.com/0EWzBZH.png" alt="Skeletonized image" width="160" height="240"/>
<img src="https://i.imgur.com/akePm7E.png" alt="Probabilistic Houghline image" width="160" height="240"/>
<img src="https://i.imgur.com/8ITicJk.png" alt="Output image" width="160" height="240"/>

# Operations

**1. Binarize**
  
   Using a specific threshold, binarize the image into black and white.

**2. Skeletonize**

   Skeletonization is a process for reducing the foreground regions in a binary image to a skeletal remnant that largely preserves the extent and connectivity of the original region while throwing away most of the original foreground pixels.

**3. Probabilistic Houghline transform**

   Houghline is a feature extraction technique that uses a voting procedure to identify straight lines. It finds the aligned points in an image that create lines. Probabilistic Hough Transform is an optimisation of Hough Transform. It doesn’t take all the points into consideration, instead take only a random subset of points and that is sufficient for line detection. It outputs  the extremes of the detected lines.  

**4. Clustering line groups & finding centroids**

   We find the line clusters from the output of houghline transform and then find the centroids of the clusters. Using the centroids we draw the final straight lines indicating the lines on the cuneiform tablet.
