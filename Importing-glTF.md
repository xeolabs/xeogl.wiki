[Lindsay Kay](), February 16, 2016

|[<img src="https://github.com/xeolabs/xeoengine/blob/master/assets/images/glTFGearbox.png" width="100%">](http://xeoengine.org/examples/#importing_gltf_gearbox)|
|--------------------------|
|xeoEngine [gearbox visualization](http://xeoengine.org/examples/#importing_gltf_gearbox), loaded from [sample model](https://github.com/KhronosGroup/glTF/tree/master/sampleModels/gearbox_assy) provided by the Khronos Group|

|[<img src="http://xeoengine.org/assets/images/gltf/glTF_explorer_medium.png" width="100%">](http://xeoengine.org/examples/#demos_ui_explorer)|[<img src="http://xeoengine.org/assets/images/gltf/glTF_flyTo_medium.png" width="100%">](http://xeoengine.org/examples/#boundaries_flyToBoundary)|[<img src="http://xeoengine.org/assets/images/gltf/glTF_buggy_medium.jpg" width="100%">](http://xeoengine.org/examples/#importing_gltf_buggy)|[<img src="http://xeoengine.org/assets/images/gltf/glTF_reciprocatingSaw_medium.png" width="100%">](http://xeoengine.org/examples/#importing_gltf_ReciprocatingSaw)|[<img src="http://xeoengine.org/assets/images/gltf/glTF_duck_medium.png" width="100%">](http://xeoengine.org/examples/#importing_gltf_duck)|
|----------|---------|----------|-----------|----------|
|[Entity Explorer Demo](http://xeoengine.org/examples/#demos_ui_explorer)|[Flying to Boundaries](http://xeoengine.org/examples/#boundaries_flyToBoundary)|[Buggy](http://xeoengine.org/examples/#importing_gltf_buggy)|[Reciprocating Saw](http://xeoengine.org/examples/#importing_gltf_ReciprocatingSaw)|[Duck with Texture](http://xeoengine.org/examples/#importing_gltf_duck)|


Contents
========

  * [Contents](Importing-glTF.md#contents)
  * [Introduction](Importing-glTF.md#introduction)
    * [Motivation](Importing-glTF.md#motivation)
  * [Techniques](Importing-glTF.md#techniques)
    * [Loading a glTF Model](Importing-glTF.md#loading-a-gltf-model)
      * [Subscribing to Model Load Completion](Importing-glTF.md#subscribing-to-model-load-completion)
      * [Switching a Model to a different glTF file](Importing-glTF.md#switching-a-model-to-a-different-gltf-file)
    * [Accessing Components in a Model](Importing-glTF.md#accessing-components-in-a-model)
      * [Querying Entity Boundaries](Importing-glTF.md#querying-entity-boundaries)
      * [Flying a Camera to an Entity](Importing-glTF.md#flying-a-camera-to-an-entity)
      * [Iterating over Components](Importing-glTF.md#iterating-over-components)
      * [Finding Components by Type](Importing-glTF.md#finding-components-by-type)
      * [Querying a Model's Boundary](Importing-glTF.md#querying-a-models-boundary)
      * [Rendering a Model's Boundary](Importing-glTF.md#rendering-a-models-boundary)
    * [Transforming a Model](Importing-glTF.md#transforming-a-model)
  * [Supported glTF Elements](Importing-glTF.md#supported-gltf-elements)
  * [Acknowledgements](Importing-glTF.md#acknowledgements)


# Introduction

[glTF](https://github.com/KhronosGroup/glTF) (GL Transmission Format) is an efficient and extensible runtime asset 
delivery format that bridges the gap between content authoring tools and WebGL/OpenGL-based viewing applications. 

[xeoEngine](xeoEngine) is a WebGL-based 3D visualization engine which supports glTF as its native data format. xeoEngine 
intentionally does not (yet) load animations, cameras and lights from glTF. Instead, it focuses on loading **static models** while allowing you to access their components via 
its scene graph API, so that you can programmatically rig them with your own tweens, lights, cameras and so on. Also, xeoEngine 
(currently) ignores glTF shaders, opting instead to rely on its own internally-generated shaders.  
  
In this tutorial, we're going to load the sample gearbox model (shown below) and show how to interact with its elements 
via the xeoEngine API. For the purposes of this tutorial, the glTF file has been modified slightly by adding IDs to some 
of its elements, so that we can easily find them within the xeoEngine scene graph.

If you're not already familiar with xeoEngine, I recommend reading the [quick start guide]() first.

## Motivation

* Load parts assemblies from glTF
* Ability to animate transforms via XEO API
* Ability to switch visibility and transparency of entities via XEO API
* Ability to query boundaries of entities via XEO API for viability culling and camera focusing
* Transform glTF into an optimal XEO scene graph, while maintaining ability to find nodes, given knowledge of the structure of the glTF graph  
 
# Techniques

## Loading a glTF Model

Loading a glTF file is as simple as creating a [Model](http://xeoengine.org/docs/classes/Model.html) component:

````javascript
var gearboxModel = new XEO.Model({
   id: "gearbox",
   src: "models/gltf/gearbox/gearbox_assy.gltf"
});
````

This particular Model is implicitly created within xeoEngine's default [Scene](http://xeoengine.org/docs/classes/Scene.html), since 
we didn't specify a Scene to its constructor. Internally, xeoEngine lazy-creates the default Scene at this point, along 
with its HTML canvas, which will fill the available space in the page. In most examples, we tend to fall back on 
xeoEngine's default Scene in order to keep the code simple. 
  
The Model's ````id```` property is optional, but we're specifying it here in order to make it easier to find 
its components within the Scene. The Model will prefix its ````id```` to all its components, and would 
     default to the value of the ````src```` property if we omitted it (which would result for some very long and unwieldy component IDs).
  
### Subscribing to load completion 
  
The Model will begin loading the glTF file immediately. We can bind a callback to get notification when loading is 
complete, which will fire immediately if the Model happens to have already loaded:
  
````javascript
gearboxModel.on("loaded", function() {
        // Model has loaded!
    });
````

### Switching to a different glTF file

Virtually everything in xeoEngine is dynamically runtime-editable (with a view to supporting live coding, plus perhaps a 
graphical node-based scene builder at some point). We'll stick with the gearbox glTF file for this 
tutorial, but if required, we could switch the Model to a different glTF file at any time by updating the value of 
its ````src```` property:

````javascript
gearboxModel.src = "models/gltf/buggy/buggy.gltf"
````

## Accessing Model Components

Once the Model has finished loading, its Scene will contain various [Components](http://xeoengine.org/docs/classes/Component.html) that represent elements of the glTF file, which we can 
access by ID. 

### Accessing transforms

Let's update the [Transform](http://xeoengine.org/docs/classes/Transform.html) that positions the gear highlighted 
in Figure XX, causing it to move ten units along the negative Z-axis:

````javascript
var transform = gearbox.scene.components["gearbox#n274017_gear_53t-node.transform"];
transform.matrix = XEO.math.translationMat4v([0,0,-10]);
````

### Accessing entities

We can also access the Entity that represents that gear: 

````javascript
var gear53 = XEO.scene.components["gearbox#n274017_gear_53.entity"];
````

Now we can do various things with the Entity, such as toggle its visibility:

````javascript
gear53.visibility.visible = false;
````


### Querying entity boundaries

Entity's provide their object-aligned boundaries (OBB) and axis-aligned boundaries (AABB) in the Local, World, View and Canvas coordinate systems.  

**Local-space** is the 3D coordinate system that's local to the an Entity's Geometry, ie. before modelling transforms are 
applied. Each Entity provides its Local boundary as a [Boundary3D](http://xeoengine.org/docs/classes/Boundary3D.html), from 
which we can then get OBB and AABB representations: 
  
````javascript
var washer = gearbox.scene.components["gearbox#n273348_washer-node_3.entity0"];

var localBoundary = washer.localBoundary;

var aabb = localBoundary.aabb; // Object containing min/max for each axis 
var obb = localBoundary.obb; // Flattened array of eight 3D points, for the vertices of a box 
var center = localBoundary.center; // 3D point
````

We can get a notification from the Boundary3D whenever its boundary changes (which happens when we edit 
the Entity's Geometry):  

````javascript
localBoundary.on("updated", function() {
    
        var aabb = this.aabb;
        var obb = this.obb;
    
        // ...etc.

    });
````

**World-space** is the 3D coordinate system after modelling transforms are applied, and **View-space** is the 3D coordinate 
system after both modelling and viewing transforms. Entity's also provide boundaries within those as Boundary3D's, which work 
in same way as for Local-space:    

````javascript
var worldBoundary = washer.worldBoundary;
//... etc

var viewBoundary = washer.viewBoundary;
//... etc
````

**Canvas-Space** is the 2D canvas coordinate system, after the View-space coordinate system is projected by the projection transform.  

### Flying a camera to an entity

We can also fly the [Camera](http://xeoengine.org/docs/classes/Camera.html) to look entities:

````javascript
var cameraFlight = new XEO.CameraFlight(); // Uses default Camera in the default Scene
cameraFlight.flyTo("gearbox#n273348_washer-node_3.entity0");
````

### Iterating over components

For convenience, a Model holds its components in a [Collection](http://xeoengine.org/docs/classes/Collection.html), 
which allows us to process them as a set, to do things like iterate over them, get their collective boundary, and so on.

We can iterate over the Components in a Collection like this:

````javascript
var components = gearboxModel.collection.components;
for (var id in components) {
  if (components.hasOwnProperty(id)) {
      var component = components[id];
      if (component.isType("XEO.Entity")) {
         gearboxModel.log("Entity found: " + component.id);
      }
  }
}
````

or by using the convenience iterator:

````javascript
gearboxModel.collection.iterate(function(component) {
    if (component.isType("XEO.Entity")) {
        this.log("Entity found: " + component.id);
    }
});
````

* The Compontent's ````isType```` method returns ````true```` if the Component is either of the given type or is a subclass 
of the given type.  
* It's generally a bad idea to add or remove Components to and from the Collection. The contract is that the Model 
is solely responsible for adding and removing them.

### Finding components by type

A Collection also allows us to find components by type:

````javascript
var entities = gearboxModel.collection.types["XEO.Entity"];
for (var id in entities) {
  if (entities.hasOwnProperty(id)) {
      var entity = entities[id];  
      this.log("Entity found: " + entity.id);
  }
}
```` 

## Querying a Model's Boundary

````javascript
var collectionBoundary({
    collection: gearbox.collection
});

var worldBoundary = collectionBoundary.worldBoundary;

var aabb = worldBoundary.aabb; // Object containing min/max for each axis 
var obb = worldBoundary.obb; // Flattened array of eight 3D points 
var center = worldBoundary.center; // 3D point 
````

### Rendering a model's boundary

// TODO

## Transforming a Model

````javascript
var gearbox = new XEO.Model({
        id: "gearbox",
        src: "models/gltf/gearbox/gearbox_assy.gltf",
                
        transform: new XEO.Scale({
            id: "gearboxSize",
            xyz: [0.5, 0.5, 0.5],
            
            parent: new XEO.Rotate({
                id: "gearboxRotate",
                xyz: [0, 1, 0],
                angle: 0,

                parent: new XEO.Translate({
                    id: "gearboxPosition",
                    xyz: [0, 0, 0]
                })
            )}
        })
    });
````

````javascript
gearbox.transform = new XEO.Scale({
        id: "gearboxSize",
        xyz: [0.5, 0.5, 0.5],
            
        parent: new XEO.Rotate({
            id: "gearboxRotate",
            xyz: [0, 1, 0],
            angle: 0,

            parent: new XEO.Translate({
                id: "gearboxPosition",
                xyz: [0, 0, 0]
            })
        )}
    });
````

# Supported glTF Elements

| glTF Element | xeoEngine Component   | Component ID | Notes |
|--------------|-----------------------|--------------|-------|
| mesh         | [XEO.Entity]()        |5#n274242_hub-node_1.entity_0           |       |
|              | [XEO.Geometry]()      |              |       |
|              | [XEO.Transform]()     |              |       |
|              | [XEO.Translate]()     |              |       |
|              | [XEO.Rotate]()        |              |       |
|              | [XEO.Scale]()         |              |       |
|              | [XEO.PhongMaterial]() |              |       |
|              | [XEO.Texture]()       |              |       |



# Acknowledgements

* [Khronos Group]()
* [Patrick Cozzi]() and [Tony Parisi]() for the glTF specification and accompanying tutorials
* [Tony Parisi]() for the [boilerplate glTF parser]() on which xeoEngine's parser is based   










