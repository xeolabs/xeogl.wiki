Oh no, more API changes! But not big ones, and easy to update your code for.

In case you need the previous version of xeogl, I've tagged a pre-release here: https://github.com/xeolabs/xeogl/releases/tag/v0.5

## Removed Components

I've removed these component classes and moved their properties into [xeogl.Entity](http://xeogl.org/docs/classes/Entity.html):

* ````xeogl.Modes````
* ````xeogl.Visibility````
* ````xeogl.Cull````
* ````xeogl.Stationary````
* ````xeogl.Billboard````
* ````xeogl.Layer````

My rationale is that its usually more useful for each ````Entity```` to have its own separate copy of this sort of state, rather than share it with other ````Entities```` via components (ie. the ones I just removed). When sharing components, we never really knew if, for example, a ````Visibility```` attached to a target ````Entity```` is also attached to other ````Entities```` as well, and that updating it will inadvertently show or hide those ````Entities````. 

## Better glTF Loading

Yip I finally rewrote the glTF parser to load glTF 2. It basically loads what's useful for static model visualization, which is the current scope of xeogl:

* Geometries
* Transforms
* Standard metal-rough PBR material
* KHR_materials_pbrSpecularGlossiness
* KHR_materials_common

## Completed Materials Transparency

While upgrading glTF support, I also improved the way materials specify transparency. 

I took cues from the glTF 2 spec and made these changes to [xeogl.MetallicMaterial](http://xeogl.org/docs/classes/MetallicMaterial.html), [xeogl.SpecularMaterial](http://xeogl.org/docs/classes/SpecularMaterial.html) and
 [xeogl.PhongMaterial](http://xeogl.org/docs/classes/PhongMaterial.html):

* renamed ````opacity```` to ````alpha````, and
* added ````alphaMode```` and ````alphaCutoff````.

Check out the API docs of those components for how to use these new properties.