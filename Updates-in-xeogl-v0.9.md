
## Getting and setting the default scene

## Anatomy of a component class definition

```` javascript
// Define the ColoredTorus component class

class ColoredTorus extends xeogl.Component {

    // Optional - only needed if we want to find all 
    // ColoredTorus types in their Scene.

    get type() {
        return "xeogl.ColoredTorus";
    }

    init(cfg) {

        super.init(cfg);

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

    // The color of this ColoredTorus.

    set color(color) {
        this._torus.material.baseColor = color || [0.5, 0.5, 0.5];

        // Fire change events for the color property
        this.fire("color", this._torus.material.baseColor);
    }

    get color() {
        return this._torus.material.baseColor;
    }

    // This destroy() isn't even needed since we can just use xeogl.Component.destroy(),
    // but we'll define it to show how it's done. 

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