[xeogl](http://xeogl.org) is a WebGL-based engine for quick and easy 3D visualization on the Web. In this first tutorial we'll create the spinning torus shown in the screenshot below. 
        
<a href="http://xeogl.org/examples/#geometry_primitives_torus"><img src="http://xeogl.org/assets/images/torus.png" width="500px"></a>
      
Contents
========

 * [Creating a 3D Scene](#creating-a-3d-scene)
 * [Defaults](#defaults)
 * [Animating](#animating)
 * [Learn More](#learn-more)


## Creating a 3D Scene

First, include [xeogl.min.js](https://github.com/xeolabs/xeogl/tree/master/build) in your HTML page:
````html
<script src="xeogl.min.js"/>
````

Next, using the JavaScript API, create the 3D scene as an entity-component graph, as shown in the diagram below. Note how a
[Scene](http://xeogl.org/docs/classes/Scene.html) is basically a container
of [Components](http://xeogl.org/docs/classes/Component.html) that are tied together
by [Entities](http://xeogl.org/docs/classes/Entity.html).

````javascript
var scene = new xeogl.Scene();

var material = new xeogl.PhongMaterial(scene, {
    diffuse: [ 0.6, 0.6, 0.7 ]
});

var geometry = new xeogl.TorusGeometry(scene);

var mesh = new xeogl.Mesh(scene, {
    material: material,
    geometry: geometry
});
````
<img src="http://xeogl.org/assets/images/conceptScene.png">

## Defaults

xeogl provides defaults for pretty much everything, which means that we only need to create things wherever we need to override those defaults. For our [Mesh](http://xeogl.org/docs/classes/Mesh.html), we provided our
own [PhongMaterial](http://xeogl.org/docs/classes/PhongMaterial.html) and [Geometry](http://xeogl.org/docs/classes/Geometry.html) components, leaving
the Mesh to fall back on the [Scene](http://xeogl.org/docs/classes/Scene.html)'s default flyweight instances for all the other components it needs.

## Animating

Animate [Scenes]() by updating properties on their components.

````javascript
material.on("diffuse", function(value) {
    console.log("Material diffuse is now: " + value);
});
````
Likewise, you can update properties on any of the Scene's components, such as the 
default [Camera](http://xeogl.org/docs/classes/Camera.html), which we'll orbit a little bit on each frame:
````javascript
scene.on("tick", function () {
    scene.camera.orbitYaw(0.6);
    scene.camera.orbitPitch(0.3);
});
````

## Learn More

* [API Docs](http://xeogl.org/docs)
* [Examples](http://xeogl.org/examples)