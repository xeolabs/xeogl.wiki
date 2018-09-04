WIP

## Anatomy of a component class definition

```` javascript
xeogl.Skybox = class xeoglSkyBox extends xeogl.Component {

    init(cfg) {
        super.init(cfg);

        //...

        this.size = cfg.size; 
        this.active = cfg.active;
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