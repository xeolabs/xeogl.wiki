xeoEngine's scene graph is designed to be simple and logical to use, however that also makes it inefficient for xeoEngine to 
 traverse when rendering each frame, especially if we're trying to sustain 60FPS. xeoEngine deals with this by dynamically 
 compiling the scene graph to an internal *render graph* that is very efficient to traverse and render. As the scene graph 
 changes, xeoEngine internally keeps the render graph synchronized.
 
 The render graph consists of objects, each having a set of state changes (variable loads, buffer binds, draw calls etc) to apply to WebGL in order 
  to render itself. The objects are sorted in order to apply the state changes in the most optimal order possible. 

#### State Sorting
The state sorting mentioned earlier is crucial to performance. The sort order is chosen to make WebGL do the 
   least amount of thrashing with binding and unbinding textures and geometry, while at the same time enforcing the 
   *render binning* set up by [Layer](http://xeoengine.org/docs/classes/Layer.html) and [Stage](http://xeoengine.org/docs/classes/Stage.html) components, 
   as well as the *transparency binning* (opaque objects before transparent objects for alpha blending) set up by [Modes](http://xeoengine.org/docs/classes/Modes.html) components. 
    
The snippet below, taken from WebGL renderer at the core of xeoEngine as of writing this page, assigns sort keys to the objects within the 
  render graph. Hopefully that gives some insight into how the ordering is determined. When rendering the objects, the state changes 
  for each object will then be applied in the object-sorted order, determined by the sort key on each object. 
       
````Javascript
    /**
     * Generates object state sort keys
     */
    XEO.renderer.Renderer.prototype._makeStateSortKeys = function () {
        var object;
        for (var i = 0, len = this._objectListLen; i < len; i++) {
            object = this._objectList[i];
      
            object.sortKey =
                ((object.stage.priority + 1) * 10000000000000000)
                + ((object.modes.transparent ? 2 : 1) * 100000000000000)
                + ((object.layer.priority + 1) * 10000000000000)
                + ((object.program.id + 1) * 100000000)
                + ((object.material.id + 1) * 10000)
                + object.geometry.id;
            }
        }
    };
````
