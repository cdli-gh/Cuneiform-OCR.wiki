# Synthetic Image data generation 

#### Table of Contents   
* [Pipeline](#pipeline) 

* [3d-Model](#3d-Model) 

* [Operations](#operations)  

# Pipeline

<img src="https://i.imgur.com/X5PaYoU.jpg" alt="Pipeline" width="1072.5" height="737.5" />


# 3d-Model

We use Blender software to prepare the 3d models for rendering.

Download blender [here](https://www.blender.org/download/).

The 3d models can be downloaded [here](https://drive.google.com/file/d/1uI47DlPyS7dagYVzl8zA9DiOmQFtw5q3/view?usp=sharing).

### Preparing the model

* Switch to cycles render.
* Import the respective model, switch to object mode.
* If the axis of the model is not at object's center of mass, do: `Ctrl + Alt + Shift + c` and choose Origin to Center of Mass (Surface).

* Center the model at x,y,z = 0. Change the x,y,z rotation such that the model reading orientation matches with the xy axis orientation at the bottom-left corner.

* Select the Camera object, change location(x,y) & rotation to 0. Lift the camera along z such that the camera view covers the whole tablet model (`View -> Camera`).

* Select the Lamp object, go to: `Object data -> Lamp -> select Area -> Use Nodes`. Change the location & rotation of the lamp such that it is above the tablet model and shifted by y-units such that it would create the necessary shading for the cuneiform signs and lines when they are imprinted. We can also adjust the strength of the lamp.

* Some of the models have high triangle count(ie; takes a lot of memory). Since we are using height maps to map the textures rather than displacement maps, we can reduce this complexity without affecting the quality of the rendered image. We use the decimate modifier, apply it on the model : `Object modifiers -> Add modifiers -> Decimate `. We can reduce the collapse ratio to `0.1-0.2` (as long as the model doesn't get too choppy). Also make sure to apply smooth shading : `Tool -> Edit -> Shading: Smooth` to blur the sharp edges.

* Next get rid of the [imprinted characters](https://i.imgur.com/rCJcsag.png) by : `Sculpt mode -> Tools -> Brush -> Smooth brush`. [Flatten](https://i.imgur.com/07PeH2t.png) the obverse and reverse surface. The model is now ready for applying textures and cuneiform sign templates.

* We now have two different looking surfaces(obverse, reverse). We can augment more tablet shapes by scaling the model in x,y,z axis.

* Our b/w sign templates are rectangular. Hence make a plane `Add -> Mesh -> Plane`, center it to x,y,z = 0. Now scale the plane such that the cuneiform tablet model just fits within the interior of the plane. We get the [x,y dimension ratios](https://i.imgur.com/jH2Zpms.png). This will be the sign template dimensions eg; 252 x 361 pixels. 

* Create another plane for background, center it and scale. Go to : `Material -> Add new material -> Use nodes -> change color to black`.

### Applying the model material and shaping the node structure for realism

* Switch to compositing view from the top toolbar.
* Select tablet model, then do: `Material -> Add new material -> Use nodes -> Surface -> Principled BSDF`.
* Switch to edit mode, `click A(to select all vertices,edges) -> click U -> smart UV project`. This will unwrap the model and project all the faces to a 2d plane which will be used for texture mapping. 
* Change current editor type for area to Node editor. You will [see](https://i.imgur.com/53kLgNY.png) a Principled BSDF shader connected to MaterialOutput. 
* Using the following [node map](https://i.imgur.com/SGPrwTH.png) diagram build it. 
  * Red node corresponds to the color of the tablet material.
  * Pink node corresponds to specular map data. Make sure it takes the non-color data. Also invert the color ramp (<-> symbol) so that black = more reflection, white = less reflection.
  * Orange node is the non-color data for the texture height map. 
  * Green node is the b/w sign template input, we use this as a height map to imprint on the model. This node takes a attribute input, ie; placement of it's uv map across the sign template. We give it UVMap.001.

<img src="https://i.imgur.com/SGPrwTH.png" alt="Pipeline" width="658" height="303" />


 

# Operations

