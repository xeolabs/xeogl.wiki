## glTF

````JavaScript
var gearbox = new XEO.Model({
    src: "models/gltf/gearbox/gearbox.gltf",
    options: {
        cameras: false
    }
});
````
#### Options
#### Component Representation

#### Getting the World-Space Boundary

````JavaScript
var groupBoundary = new XEO.GroupBoundary({
    group: gearbox.group
});

var groupBoundaryIndicator = new XEO.GameObject({
    geometry: new XEO.BoundaryGeometry({
        boundary: groupBoundary.worldBoundary
    }),
    material: new XEO.PhongMaterial({
        diffuse: [0.5, 1.0, 0.5],
        emissive: [0.5, 1.0, 0.5],
        lineWidth: 2
    })
});
````

