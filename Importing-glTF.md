**Note that this document is at DRAFT status and xeoEngine is still in beta.**

|[<img src="https://github.com/xeolabs/xeoengine/blob/master/assets/images/glTFGearbox.png" width="100%">](http://xeoengine.org/examples/#importing_gltf_gearbox)|
|--------------------------|
|xeoEngine [gearbox visualization](http://xeoengine.org/examples/#importing_gltf_gearbox), loaded from [sample model](https://github.com/KhronosGroup/glTF/tree/master/sampleModels/gearbox_assy) provided by the Khronos Group|

|[<img src="http://xeoengine.org/assets/images/gltf/glTF_explorer_medium.png" width="100%">](http://xeoengine.org/examples/#demos_ui_explorer)|[<img src="http://xeoengine.org/assets/images/gltf/glTF_flyTo_medium.png" width="100%">](http://xeoengine.org/examples/#boundaries_flyToBoundary)|[<img src="http://xeoengine.org/assets/images/gltf/glTF_buggy_medium.jpg" width="100%">](http://xeoengine.org/examples/#importing_gltf_buggy)|[<img src="http://xeoengine.org/assets/images/gltf/glTF_reciprocatingSaw_medium.png" width="100%">](http://xeoengine.org/examples/#importing_gltf_ReciprocatingSaw)|[<img src="http://xeoengine.org/assets/images/gltf/glTF_duck_medium.png" width="100%">](http://xeoengine.org/examples/#importing_gltf_duck)|
|----------|---------|----------|-----------|----------|
|[Entity Explorer Demo](http://xeoengine.org/examples/#demos_ui_explorer)|[Flying to Boundaries](http://xeoengine.org/examples/#boundaries_flyToBoundary)|[Buggy](http://xeoengine.org/examples/#importing_gltf_buggy)|[Reciprocating Saw](http://xeoengine.org/examples/#importing_gltf_ReciprocatingSaw)|[Duck](http://xeoengine.org/examples/#importing_gltf_duck)|


Contents
========

  * [Introduction](Importing-glTF.md#introduction)
    * [Motivation](Importing-glTF.md#motivation)
  * [Techniques](Importing-glTF.md#techniques)
    * [Loading a glTF Model](Importing-glTF.md#loading-a-gltf-model)
      * [Subscribing to load completion](Importing-glTF.md#subscribing-to-load-completion)
      * [Switching to a different glTF file](Importing-glTF.md#switching-to-a-different-gltf-file)
    * [Accessing Model Components](Importing-glTF.md#accessing-model-components)
      * [Accessing transforms](Importing-glTF.md#accessing-transforms)
      * [Accessing entities](Importing-glTF.md#accessing-entities)
      * [Querying entity boundaries](Importing-glTF.md#querying-entity-boundaries)
      * [Flying a camera to an entity](Importing-glTF.md#flying-a-camera-to-an-entity)
      * [Iterating over components](Importing-glTF.md#iterating-over-components)
      * [Finding components by type](Importing-glTF.md#finding-components-by-type)
    * [Querying a Model's Boundary](Importing-glTF.md#querying-a-models-boundary)
      * [Rendering a model's boundary](Importing-glTF.md#rendering-a-models-boundary)
    * [Attaching Transforms to Models](Importing-glTF.md#attaching-transforms-to-models)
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

* Load CAD parts assemblies from glTF
* Access loaded entities via the xeoEngine API to dynamically update their transforms, visibility and appearance
* Query and track the Model, World, View and Canvas-space boundaries of entities via the xeoEngine API  
 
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

TODO: A diagram showing the mapping between glTF and xeoEngine components.
 
### Accessing transforms

Let's update the [Transform](http://xeoengine.org/docs/classes/Transform.html) that positions the gear highlighted 
in Figure XX, causing it to move ten units along the negative Z-axis. We'll get the Transform by ID:

````javascript
var transform = 
  gearbox.scene.components["gearbox#n274017_gear_53t-node.transform"];
transform.matrix = XEO.math.translationMat4v([0,0,-10]);
````

Note the format of the Transform's ID:
 
 ````<Model ID>#<glTF node ID>.transform````
 
The part before the hash is the ID of the Model, then the ID of the glTF node that contains the transform, followed 
by "transform" to distinguish the transform's ID from other components loaded from elements on the glTF node. 

### Accessing entities

We can also access the [Entity](http://xeoengine.org/docs/classes/Entity.html) that represents that gear: 
````javascript
var gear53 = XEO.scene.components["gearbox#n274017_gear_53.entity.0"];
````

Now we can do various things with the Entity, such as toggle its visibility:
````javascript
gear53.visibility.visible = false;
````

Note the format of the Entity's ID:
 ````<Model ID>#<glTF node ID>.entity.<glTF mesh index>````
 
A glTF scene node can contain multiple meshes, and for each mesh xeoEngine creates a separate Entity. As before, the part 
before the hash is the ID of the Model, followed by the ID of the glTF node, then "entity" to signify that this is an Entity ID, 
followed by an index to differentiate the mesh from others on the glTF node. 

### Querying entity boundaries
[Entity](http://xeoengine.org/docs/classes/Entity.html)'s provide their object-aligned boundaries (OBB) and axis-aligned boundaries (AABB) in the Local, World, View and Canvas coordinate systems.  

**Local-space** is the 3D coordinate system that's local to the an Entity's [Geometry](http://xeoengine.org/docs/classes/Geometry.html), ie. before modelling transforms are 
applied. Each Entity provides its Local boundary as a [Boundary3D](http://xeoengine.org/docs/classes/Boundary3D.html), from 
which we can then get OBB and AABB representations: 
````javascript
var washer = gearbox.scene.components["gearbox#n273348_washer-node_3.entity.0"];

var localBoundary = washer.localBoundary;

var aabb = localBoundary.aabb; // Object containing 3D min/max for each axis 
var obb = localBoundary.obb; // Flattened array of eight 3D box vertices 
var center = localBoundary.center; // 3D point
````

Local-space Boundary3Ds automatically update whenever their Entity's Geometries are edited. We can subscribe to notifications 
of their boundary updates like so:
````javascript
localBoundary.on("updated", function() {    
      var aabb = this.aabb;
      var obb = this.obb;
      var center = this.center;
      // ...etc.
  });
````

**World-space** is the 3D coordinate system after modelling transforms are applied, and **View-space** is the 3D coordinate 
system after both modelling and viewing transforms. Entity's also provide boundaries within those as Boundary3D's, which work 
in same way as the Local-space ones we just saw:    

````javascript
var worldBoundary = washer.worldBoundary;
//... etc

var viewBoundary = washer.viewBoundary;
//... etc
````

World-space Boundary3Ds automatically update whenever their Entity's Geometries or modelling Transforms are updated. View-space 
Boundary3Ds automatically update whenever their Entity's Geometries, modelling Transforms or associated 
[Camera](http://xeoengine.org/docs/classes/Camera.html)'s view transformations are updated. Subscribe to updates on those in the same way as shown above for Local-space Boundaries.

**Canvas-Space** is the 2D canvas coordinate system after modelling, viewing and projection transforms are applied. Each 
Entity provides its Canvas boundary as a [Boundary2D](http://xeoengine.org/docs/classes/Boundary2D.html), which provides 
a 2D AABB representation, along with a center point.                     
````javascript
var canvasBoundary = washer.canvasBoundary;

var aabb = canvasBoundary.aabb; // Object containing 2D min/max for each axis  
var center = canvasBoundary.center; // 2D point
````

Boundary2Ds automatically update their boundaries whenever their Entity's Geometry, modelling Transforms, or Cameras viewing
 or projection transforms are updated. As with Boundary3Ds, we can subscribe to their boundary updates like so:
````javascript
canvasBoundary.on("updated", function() {    
     var aabb = this.aabb;
     var center = this.center;
     // ...etc.
  });
````

### Flying a camera to an entity
Use a [CameraFlight](http://xeoengine.org/docs/classes/CameraFlight.html) to fly the [Camera](http://xeoengine.org/docs/classes/Camera.html) to look at entities:
````javascript
var cameraFlight = new XEO.CameraFlight(); 
cameraFlight.flyTo("gearbox#n273348_washer-node_3.entity.0");
````
This CameraFlight is flying the default scene Camera to the World-space boundary of the given Entity. CameraFlights are
 pretty flexible - they can be set up to control different Cameras, as well as fly to anything that provides an AABB or OBB. 
 
### Iterating over components
For convenience, a Model holds its components in a [Collection](http://xeoengine.org/docs/classes/Collection.html), 
which allows us to process them as a set, to do things like iterate over them, get their collective boundary etc.

Iterate over the Components in a Model's Collection like so:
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

* Note how we can check the type of each Component using its ````isType```` method, which returns ````true```` if the Component 
is of the given type or is a subclass of the given type.  
* It's a bad idea to add or remove Components to and from a Model's Collection; the Model 
is responsible for the life cycles of the components within its Collection.

### Finding components by type

A Collection also organizes its components by type:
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
Use a [CollectionBoundary](http://xeoengine.org/docs/classes/CollectionBoundary.html) to get the collective World-space 
AABB and OBB of the Entities within the Model's Collection. 
````javascript
var collectionBoundary = new XEO.CollectionBoundary({
    collection: gearbox.collection
});

var worldBoundary = collectionBoundary.worldBoundary;

var aabb = worldBoundary.aabb; // Object containing min/max for each axis 
var obb = worldBoundary.obb; // Flattened array of eight box vertices 
var center = worldBoundary.center; // 3D point
````
The Boundary3D provided by the CollectionBoundary will automatically update whenever the Model is loaded from a 
different source, or whenever the Geometry or Transforms on the Model's Entities are updated. 

As shown earlier. we can subscribe to updates on the Boundary3D like so:
  
````javascript
worldBoundary.on("updated", function() {
      
     var aabb = this.aabb;
     var obb = this.obb;
      
     // ...etc.
  
});
````

### Rendering a model's boundary
// TODO

## Attaching Transforms to Models
Like Entities, Models can be attached to the leaves of transform hierarchies, to scale, rotate and translate 
them within the World coordinate system. 

Transform hierarchies can be attached through Model constructors: 

````javascript
// Creating a transform hierarchy within the Model constructor
var gearbox = new XEO.Model({
        id: "gearbox",
        src: "models/gltf/gearbox/gearbox_assy.gltf",
                
        transform: new XEO.Scale({            
            xyz: [0.5, 0.5, 0.5],
            
            parent: new XEO.Rotate({                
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
Alternatively, following xeoEngine's emphasis on complete scene mutability, existing Model instances can be dynamically attached to transform hierarchies: 

````javascript
// Bolting an existing Model to a transform hierarchy
gearbox.transform = new XEO.Scale({        
        xyz: [0.5, 0.5, 0.5],
            
        parent: new XEO.Rotate({
            xyz: [0, 1, 0],
            angle: 0,

            parent: new XEO.Translate({
                id: "gearboxPosition",
                xyz: [0, 0, 0]
            })
        )}
    });
````

We can then animate the transforms in the usual way:

````javascript
// Walk up the Model's transform hierarchy to the Rotate
// and update its angle 
gearbox.transform.parent.angle++;

// Walk up the Model's transform hierarchy to the Translate 
// and update its translation vector
gearbox.transform.parent.parent.xyz = [2,0,0];

// Alternatively, since we put IDs on the transform components, 
// we can find them by ID
var translate = gearbox.scene.components["gearboxPosition"];
translate.xyz = [2,0,0];

````

# Acknowledgements

* [Khronos Group]()
* [Patrick Cozzi]() and [Tony Parisi]() for the glTF specification and accompanying tutorials
* [Tony Parisi]() for the [boilerplate glTF parser]() on which xeoEngine's parser is based   










