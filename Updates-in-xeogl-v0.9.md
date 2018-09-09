[WORK IN PROGRESS]
[TODO: Copy in some notes from the ES6 issue ticket: https://github.com/xeolabs/xeogl/issues/272]

## Getting and setting the default scene

In v0.8 we can set and get the current default ````xeogl.Scene```` via the static ````xeogl.scene```` property. In v0.9, I've just replaced that property with ````xeogl.getDefaultScene()```` and ````xeogl.setDefaultScene( myScene )````. 
 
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