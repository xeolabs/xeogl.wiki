WIP
## Getting and setting the default scene

## Anatomy of a component class definition

```` javascript
xeogl.Skybox = class xeoglSkyBox extends xeogl.Component {

    init(cfg) {
        super.init(cfg);

        //...

        this.size = cfg.size; 
        this.active = cfg.active;
    }

    get type() {
        return "xeogl.Skybox";
    }

    set size(value) {
        //...
    }

    get size() {
        //...
    }

    set active(value) {
        //...
    }

    get active() {
        //...
    }

    destroy() {
        super.destroy();
    }
};
````

````javascript
var skybox = new xeogl.Skybox({
    size: 2000
});

skybox.size = 3000;

var scene = skybox.scene;
skybox = scene.types["xeogl.Skybox"];

skybox.destroy();
````