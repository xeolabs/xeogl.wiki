#### 1. Download IFC models

We'll use IFC models from the [Schependomlaan](https://github.com/openBIMstandards/DataSetSchependomlaan) dataset, which is pretty much the BIM equivalent of the "Utah Teapot". 

#### 2. Download and Install Pipeline Tools

We'll use these CLI tools to transform IFC into glTF:

* [ifcConvert](http://ifcopenshell.org/ifcconvert.html) to convert IFC files to DAE
* [COLLADA2GLTF](https://github.com/KhronosGroup/COLLADA2GLTF) to convert DAE to glTF
* [gltf-pipeline](https://github.com/AnalyticalGraphicsInc/gltf-pipeline) to optimize glTF

We'll assume that these are installed relative to the current working directory.

#### 3. Convert IFC to COLLADA:

````
./IfcConvert schependomlaan.ifc  schependomlaan.dae
````

#### 4. Convert COLLADA to glTF 2.0:

````bash
./COLLADA2GLTF/build/COLLADA2GLTF-bin -i schependomlaan.dae -o schependomlaan.gltf
````

Optionally, we can do a bunch of optimizations to the glTF, such as compress geometry: 

````
node ./gltf-pipeline/bin/gltf-pipeline.js -i schependomlaan.gltf -o schependomlaan.optimized.gltf
````
TODO: Code for example scene to load this model.
