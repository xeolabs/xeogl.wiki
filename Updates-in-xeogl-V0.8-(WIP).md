[![screenshot from 2018-02-01 02-02-50](https://thepracticaldev.s3.amazonaws.com/i/7jdv6pejha2lxtjr9rcc.gif)](http://xeogl.org/examples/#importing_gltf_OfficePlan)

[[Run demo](http://xeogl.org/examples/#importing_gltf_OfficePlan)]

# Contents

- [Overview](#overview)
- [New applications](#new-applications)
- [New Features](#new-features)
- [API changes](#api-changes)

# Overview

More API changes in [V0.8](https://github.com/xeolabs/xeogl/releases/tag/v0.8)!

In case you need the previous version of xeogl: https://github.com/xeolabs/xeogl/tree/v0.7

# New Applications

## BIMData.io

## SolidComponents 

# New Features

## Object hierarchies

[![object hierarchies](http://xeolabs.com/images/wiki/objectHierarchy.png)](http://xeogl.org/examples/#objects_hierarchy)

```` javascript
var table = new xeogl.Group({
    id: "table",
    rotation: [0, 50, 0],
    position: [0, 0, 0],
    scale: [1, 1, 1],

    children: [

        new xeogl.Mesh({ // Red table leg
            id: "redLeg",
            position: [-4, -6, -4],
            scale: [1, 3, 1],
            rotation: [0, 0, 0],
            material: new xeogl.PhongMaterial({
                diffuse: [1, 0.3, 0.3]
            })
        }),

        new xeogl.Mesh({ // Green table leg
            id: "greenLeg",
            position: [4, -6, -4],
            scale: [1, 3, 1],
            rotation: [0, 0, 0],
            material: new xeogl.PhongMaterial({
                diffuse: [0.3, 1.0, 0.3]
            })
        }),

        new xeogl.Mesh({// Blue table leg
            id: "blueLeg",
            position: [4, -6, 4],
            scale: [1, 3, 1],
            rotation: [0, 0, 0],
            material: new xeogl.PhongMaterial({
                diffuse: [0.3, 0.3, 1.0]
            })
        }),

        new xeogl.Mesh({  // Yellow table leg
            id: "yellowLeg",
            position: [-4, -6, 4],
            scale: [1, 3, 1],
            rotation: [0, 0, 0],
            material: new xeogl.PhongMaterial({
                diffuse: [1.0, 1.0, 0.0]
            })
        }),

        new xeogl.Mesh({ // Purple table top
            id: "tableTop",
            position: [0, -3, 0],
            scale: [6, 0.5, 6],
            rotation: [0, 0, 0],
            material: new xeogl.PhongMaterial({
                diffuse: [1.0, 0.3, 1.0]
            })
        })
    ]
});

var scene = table.scene;

// Find Mesh by global ID on Scene
var redLeg = scene.components["redLeg"];

// Find mesh by global ID on parent Group
var greenLeg = table.childMap["greenLeg"];

// Find mesh by index in Group's child list
var blueLeg = table.children[2];

// Periodically update transforms
scene.on("tick", function () {

    // Rotate legs
    redLeg.rotateY(0.5);
    greenLeg.rotateY(0.5);
    blueLeg.rotateY(0.5);

    // Rotate table
    table.rotateY(0.5);
    table.rotateX(0.3);
});
````
## Models within object hierarchies

[![model hierarchies](http://xeolabs.com/images/wiki/modelHierarchy.png)](http://xeogl.org/examples/#objects_hierarchy_models)

```` javascript
var models = new xeogl.Group({
    rotation: [0, 0, 0],
    position: [0, 0, 0],
    scale: [1, 1, 1],

    children: [
        new xeogl.GLTFModel({
            id: "engine",
            src: "models/gltf/2CylinderEngine/glTF/2CylinderEngine.gltf",
            scale: [.2, .2, .2],
            position: [-110, 0, 0],
            rotation: [0, 90, 0]
        }),

        new xeogl.GLTFModel({
            id: "hoverBike",
            src: "models/gltf/hover_bike/scene.gltf",
            scale: [.5, .5, .5],
            position: [0, -40, 0]
        }),

        new xeogl.STLModel({
            id: "f1Car",
            src: "models/stl/binary/F1Concept.stl",
            smoothNormals: true,
            scale: [3, 3, 3],
            position: [110, -20, 60],
            rotation: [0, 90, 0]
         })
    ]
});

var scene = models.scene;
var engine = scene.models["engine"];

scene.on("tick", function () {
    models.rotateY(.3); // Spin the whole group
    engine.rotateZ(.3); // Spin one of the models
});
````

## Edge emphasis effect

No edges | Medium edges |  Strong edges
------------ | ------------- | -------------
[![edges](http://xeolabs.com/images/wiki/edges_none.jpg)](http://xeogl.org/examples/#importing_gltf_OfficePlan) | [![edges](http://xeolabs.com/images//wiki/edges_medium.jpg)](http://xeogl.org/examples/#importing_gltf_OfficePlan) | [![edges](http://xeolabs.com/images//wiki/edges_strong.jpg)](http://xeogl.org/examples/#importing_gltf_OfficePlan)

# API changes
## Less scene mutability
## Globally-defined custom clipping planes
## Globally-defined light sources
## GLTF enhancements

