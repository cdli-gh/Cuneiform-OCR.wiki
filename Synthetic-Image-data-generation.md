#### Table of Contents   
* [Pipeline](#pipeline) 

* [3d-Model](#3d-Model) 

* [Sign-template](#sign-template)  

* [Rendering](#rendering)

# Pipeline

<img src="https://i.imgur.com/X5PaYoU.jpg" alt="Pipeline" height="471" width="715"/>

We feed the blender model with a grayscale image with signs and texture image. The model creates imprints of character signs using the sign template. From the texture map, it applies the color, roughness and reflection on the model. The factor value range for the latter were manually found, so as to imitate the surface a clay tablet. 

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
* Switch to edit mode, `click A(to select all vertices,edges) -> click U -> smart UV project`. This will unwrap the model and project all the faces to a 2d plane which will be used for texture mapping. Default map id is UVMap.
* Change current editor type for area to Node editor. You will [see](https://i.imgur.com/53kLgNY.png) a Principled BSDF shader connected to MaterialOutput. 
* Using the following [node map](https://i.imgur.com/SGPrwTH.png) diagram build it.
  * All the nodes can be added through the `Add -> Search` option in the Node editor view.
  * Red node corresponds to the color of the tablet material.
  * Pink node corresponds to specular map data. Make sure it takes the non-color data. Also invert the color ramp (<-> symbol) so that black = more reflection, white = less reflection.
  * Orange node is the non-color data for the texture height map. 
  * Green node is the b/w sign template input, we use this as a height map to imprint on the model.**Make sure the sign template dimension ratio are same as the tablet model (as obtained earlier using a plane)**. We need to give this node a separate UVMap inorder to imprint the template properly (this will be needed to make sure sign template & rendered image annotation/bounding box ratios will be the same). Put UVMap.001 for the attribute input. 
  * Purple node is the MixRGB node, put add option.   

<img src="https://i.imgur.com/SGPrwTH.png" alt="Pipeline" width="658" height="303" />

* Do: `Object Data -> UV Maps -> create new map(UVMap.001)`. 

  In compositing view open the UV editor (corresponds to UVMap.001) on area1, edit mode(for tablet model) on area 2. 

  In UV editor [load the sign template image](https://i.imgur.com/uhvDJSO.png). 

  In edit mode do: `Numpad 7 (top view) -> A (select all) -> U -> reset` [help](https://i.imgur.com/bImRTYc.png). 

  Then `hit B -> crop top view of model -> U -> project from view (Bounds)`[help](https://i.imgur.com/DWmSTwS.png). 

  Your obverse view is done now, similarly you can flip the tablet for reverse view and do the same. 

Your realistic cuneiform clay tablet should be done now. 

# Sign-template

This is the grayscale image that contains the characters and lines with a gradient effect. The gradient effect is necessary to create a wedge crease (an imitation of a stylus imprint) on the 3d-model.

The individual signs were manually cropped from the lineart svg files from CDLI's [collection](https://cdli.ucla.edu/?q=downloads). 78 signs were cropped for now and augmented using [Augmentor](https://github.com/mdbloice/Augmentor), and can be downloaded [here](https://drive.google.com/open?id=1g4JeaJrmQ8K_fh_TOYeAyd6s6grqH2Dr). The template dimensions were obtained from the 3d models, and a corresponding min, max limit for the number of lines were set. The signs and lines are randomly placed, with some tablets(1/30) having no lines. 
* sign_gradient_generation.py converts signs to gradient format and augments them.
* sign_placement.py generates templates for the required template dimension.

An annotation file is created with the character class name and their respective coordinates in the image.

# Rendering

The respective inputs are placed (b/w sign templates, texture image) and using blender's inbuilt python console, blender_render.py is run. It takes around 20-35 seconds to render an image depending on the input template dimension. 
