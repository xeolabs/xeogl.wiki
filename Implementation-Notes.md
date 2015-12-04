This document is aimed at developers who want to know a little more about the internal design of [xeoEngine](xeoEngine).

<img src="https://github.com/xeolabs/xeoengine/blob/master/assets/images/blackboard.jpg" width="100%">

Contents
=================

  * [API Design](#api)
      * [Components and Properties](#components-and-properties)
  * [Performance](#performance)
      * [Lazy Evaluation](#lazy-evaluation)
      * [Batching](#batching)
      * [Caching](#caching)
      * [Instancing](#instancing)
      * [Task Queuing](#task-queuing)
      * [Render Graph Compilation](#render-graph-compilation)

# API Design
xeoEngine is abstract and data-driven on the outside, while highly performant on the inside. Like [SceneJS](http://scenejs.org), xeoEngine's design philosophy is always to ["program to the interface"](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)) (ie. its API), without sacrificing internal performance.  

Therefore, like many 3D engines, xeoEngine's implementation is layered like an onion, with a user-friendly *logically-oriented* design at its highest layer (the scene graph API) and a WebGL-friendly *performance-oriented* design at its lowest layer (the renderer). 

Consequently, much of xeoEngine's implementation is about efficiently synchronizing state between those layers, using a few common game engine techniques, which I'll summarize here.

### Components and Properties
As described on its [website](http://xeoengine.org), a xeoEngine scene is a soup containing various types [components](http://xeoengine.org/docs/classes/Component.html) that are tied together into entities by [GameObjects](http://xeoengine.org/docs/classes/GameObject.html).

<img src="http://www.gliffy.com/go/publish/image/7304207/L.png">

xeoEngine components expose their state via *properties*, rather than getter and setter methods. This is largely sugar, to make the API feel a bit lighter to code with. It also has benefits for documentation, where we document a single property instead of a pair of accessor methods. It's also great for API cleanliness, where we have a neat semantic mapping of property names to their update events.

Compare the following two expressions - note how the property style is so much quicker to type and read:
````Javascript
myRotate.angle += 0.5; 
````

````Javascript
myRotate.setAngle(myRotate.getAngle() + 0.5);
````

In a 3D engine, properties will always need to set some sort of dirty flag when modified, to signal the engine that it needs to update the view etc. The snippet below shows how properties are defined in xeoEngine's component class definitions, using a sort of shorthand form that internally translates into [Object.defineProperty](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty) calls.    

````Javascript
var XEO.MyComponent = XEO.Component.extend({

    //..
    
    _props: {
        foo: {
            set function(value) {
                if (this._foo !== value) { // 1
                    this._foo = value; // 2
                    this.sheduleTask(...); // 3
                    this._renderer.imageDirty = true; // 4
                    this.fire("foo", this._foo); // 5
                }
            },
            get function() {
                return this._foo;
            }
        }
    },
    
    //...
}
````

So, when assigned a value, pretty much every property in the engine 

 1. ignores redundant updates, 
 2. updates the property value,
 3. possibly schedules some engine tasks for the next frame, 
 4. signals the update to the engine, and 
 5. fires a change event, which always has the same name as the property.

# Performance
### Lazy evaluation
xeoEngine tries to lazy-compute things only once they are actually needed. An example of this are the boundaries of geometries and objects. When you get,
say, a worldBoundary from a GameObject, you get a Boundary3D instance that fires "update" events whenever it´s extents change as a result of the GameObjectś 
geometry or transforms updating, but it´s not until you 
reference the Boundary3D´s **aabb** or **obb** properties that it actually builds its extents from the current state of the geometry and transforms.

### Batching
Many updates in xeoEngine, such as input, matrix cakculations or canvas size updates, are batched and processed on the next 
game loop. Because we're generally interseted in the most recent of these sorts of updates, this helps reduce the amount of 
unneccessary work done by xeoEngine.

### Caching
xeoEngine caches as much as it can, in order to avoid re-computation and garbage collection. As of writing this, garbage 
collection is looking pretty low so far (but there's always room for improvement):

<img src="https://github.com/xeolabs/xeoengine/blob/master/assets/images/garbageCollection.png" width="100%">

The [Scene]() class' [pick]() method is an example of where variables, such as vectors, are cached in a closure to be 
reused by the method:

````Javascript
XEO.Scene = XEO.Component.extend({

    //...
    
    pick: (function () {        

        var tempVec2 = XEO.math.vec2();

        //..

        return function (params) {
            params = params || {};
            params.canvasPos = params.canvasPos || tempVec2;

            //...
        }

    })()
});
````

In xeoEngine, any method that accepts a callback also accepts an optional scope on which to execute the callback. As shown in the snippet below, this lets us define a callback as a class member, so that we can reuse the callback function instead of redefining it each time we make the call. The snippet is taken from the CameraFlight component, which flies the camera to a specified position. On each scene "tick" event, we're updating the camera position to animate it. 
TODO: example of caching of callbacks to avoid GC
````Javascript  
XEO.CameraFlight = XEO.Component.extend({

    /** Initiates a camera flight animation
     */
    flyTo: function (params, callback, scope) {

        //...

        this.scene.on("tick", this._update, this);
    },

    _update: function () {
        // Update the camera animation
        //...
    }
});
````

### Instancing

### Task Queuing
When a xeoEngine component needs to perform some non-trivial task, such as generating some geometry or a matrix, it will push the task to a [FIFO queue]() for execution on the next frame. On each frame, xeoEngine pops and executes as many tasks as possible, within a per-frame time budget, leaving behind in the queue any tasks that didn’t get a chance to run within the budget, to be processed on subsequent frames. 

Care was taken when setting the size of the time budget. When too small, the task queue tends to grow large with the backlog of tasks, and interactivity gets sluggish with all the late processing. When too big, the FPS will stutter whenever there is a surge of tasks and xeoEngine attempts to execute too many of them on each frame.     

### Render Graph Compilation
High-performance engines don't typically traverse the scene graph each time they need to render a frame. That's because they would be needlessly visiting entities that are not even visible, and because scene graphs are usually designed in a logically-oriented way that is efficient for updating, but not for rendering. 

Like  [SceneJS](http://scenejs.org), xeoEngine deals with this by dynamically compiling the scene graph to an internal *render graph* that is very efficient to traverse and render. The render graph consists of nodes containing chunks of state changes to apply to WebGL (variable loads, buffer binds, draw calls etc), batched and sorted in order to issue calls to WebGL in the most optimal order possible.