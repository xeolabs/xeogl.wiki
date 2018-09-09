
## Getting and setting the default scene

In v0.8 we can set and get the current default ````xeogl.Scene```` via the static ````xeogl.scene```` property. In v0.9, I've just replaced that property with ````xeogl.getDefaultScene()```` and ````xeogl.setDefaultScene( myScene )````. 

### Background

Here's a little reminder of how this default ````xeogl.Scene```` mechanism works. 

As mentioned, in previous versions we could get and set the default Scene via a writable property on the xeogl namespace.

When you first read the property, behind the scenes it creates on-the-fly a default ````Scene```` and its canvas, before returning the ````Scene```` via the property:

```` javascript
// (v0.8 and earlier)
var myScene = xeogl.scene; // Scene and canvas created on-the-fly as we read this
````
We can also explicitly set the property to a ````xeogl.Scene```` instance:

```` javascript
// (v0.8 and earlier)
xeogl.scene = new xeogl.Scene({ ... });
````

Any components we create without specifying their ````Scene```` will be created within the default ````Scene````. When we create a component without having first read or set that ````xeogl.scene```` property, then the default ````xeogl.Scene```` will be created implicitly, on-the-fly, and ````xeogl.scene```` will be set to it.

```` javascript
// Since we already read that xeogl.scene property, and hence created the 
// default xeogl.Scene, these particular components will be created within that xeogl.Scene.
var mesh = new xeogl.Mesh({
    geometry: new xeogl.TorusGeometry(),
    material: new xeogl.MetallicMaterial({
        baseColor: [1.0, 0.0, 0.0]
    })
});
````
BTW if we really want to specify which ````xeogl.Scene```` to add our components to, we can always supply that ````xeogl.Scene```` to their constructors:

```` javascript
// Since we already read that xeogl.scene property, and hence created the 
// default xeogl.Scene, these particular components will be created within that xeogl.Scene.
var mesh = new xeogl.Mesh(someOtherScene,{
    geometry: new xeogl.TorusGeometry(someOtherScene,),
    material: new xeogl.MetallicMaterial(someOtherScene,{
        baseColor: [1.0, 0.0, 0.0]
    })
});
````
 
## Subclassing xeogl component classes

xeogl components are now ES6 classes. Therefore, if you extend those components, your subclasses will now look like this:

```` javascript
// Define the ColoredTorus component class

class ColoredTorus extends xeogl.Component {

    // Optional - only needed if we want to find all 
    // ColoredTorus components by type in their Scene.

    get type() {
        return "xeogl.ColoredTorus";
    }

    // The component "constructor", which initializes the component instance:

    init(cfg) {

        super.init(cfg); // Make sure you call the superclass constructor!

        // Note how each component is instantiated with a reference
        // to this ColoredTorus, This means they will be automatically
        // destroyed when this ColoredTorus is destroyed.

        this._torus = new xeogl.Mesh(this, {
            geometry: new xeogl.TorusGeometry(this, {radius: 2, tube: .6}),
            material: new xeogl.MetallicMaterial(this, {
                baseColor: [1.0, 0.5, 0.5],
                roughness: 0.4,
                metallic: 0.1
            })
        });

        this.color = cfg.color;
    }

    // Properties are now defined as ES6 properties:

    set color(color) {
        this._torus.material.baseColor = color || [0.5, 0.5, 0.5];

        // Fire change events for the color property
        this.fire("color", this._torus.material.baseColor);
    }

    get color() {
        return this._torus.material.baseColor;
    }

    // The component "destructor", which releases any resources set up 
    // by the init() method (the "constructor"). This overrides the 
    // super class' init() method, and needs to invoke that. 

    // If your subclass doesn't set up any resources, however, then you 
    // don't need to define it, however, we'll define it here for 
    // demonstration.

    destroy() {
        super.destroy();
    }
}

// Instantiate a ColoredTorus (in the default xeogl.Scene)
var coloredTorus = new ColoredTorus({
    id: "myColoredTorus",
    color: [0.3, 1.0, 0.3]
});

// Find all the ColoredTorus instances in the default scene
var scene = xeogl.getDefaultScene();
var coloredTorii = scene.types["xeogl.ColoredTorus"];

// Find our ColoredTorus
coloredTorus = coloreTorii["myColoredTorus"];

// Update the ColoredTorus color property
coloredTorus.color = [0.3, 0.3, 1.0];

coloredTorus.destroy();
````

### Examples

* [Basic component subclass](http://xeogl.org/examples/#extending_component_basic)
* [Basic component with change events](http://xeogl.org/#examples/extending_component_change_events)
* [Basic component with auto child component destruction](http://xeogl.org/examples/#extending_component_childCleanup)

Click the VIEW SOURCE button in those examples to view their source code.