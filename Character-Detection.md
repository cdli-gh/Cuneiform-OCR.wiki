# Model

We use the Mask RCNN model for character detection. It is a state of the art object detection model and also suits our synthetic dataset very well. Mask R-CNN extends the Faster RCNN model with instance segmentation. Instance segmentation is the task of identifying object outlines at the pixel level, allowing for increased accuracy to identify small differences between cuneiform signs.

More can be read here: [Mask RCNN 1](https://engineering.matterport.com/splash-of-color-instance-segmentation-with-mask-r-cnn-and-tensorflow-7c761e238b46), [Mask RCNN 2](https://github.com/matterport/Mask_RCNN), [Faster RCNN](https://medium.com/@smallfishbigsea/faster-r-cnn-explained-864d4fb7e3f8).

# Details

The maskrcnn model takes in a json file with the respective mask coordinates of the signs and their class names. This file contains the coordinate information for all images. Since we created the synthetic dataset with a grayscale sign template to imprint on the 3d model, we already have the masks. We calculate the mask coordinates using opencv contours. 

Initially we trained the model for 20 classes. 

We used 978 synthetic images for training, 500 for validation. The model trained for 372 iterations (100 steps for each iteration) in around 30 hours reporting an mAP of 57.1% for 498 synthetic test samples. 

GPU used: 4x GTX 1080
Cuda: 9.2
Tensorflow: 1.10
Cudnn: 7.1

# Results

<img src="https://i.imgur.com/Yaqhdca.jpg" width="300" height="401.5"> <img src="https://i.imgur.com/evjfuBq.jpg" width="300" height="401.5"> <img src="https://i.imgur.com/6yPoT2B.jpg" width="300" height="401.5"> <img src="https://i.imgur.com/OXlHkaM.jpg" width="300" height="401.5"> 

