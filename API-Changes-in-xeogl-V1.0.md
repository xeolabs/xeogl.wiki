Oh no, even more API changes! But good ones, if you're using xeogl with large models.

One of my BIM clients recently required xeogl to interactively visualize glTF models with more than 100K entities, so this is a partial rewrite, with some new features and optimizations, to make that possible.

From this point on, the xeogl API will be geared specifically for applications in CAD and architectural/BIM visualization.

In case you need the previous version of xeogl, I've tagged a pre-release here: https://github.com/xeolabs/xeogl/releases/tag/v0.6

[WIP]

## New features

#### Ghost and Highlight Effects

#### LambertMaterial

## API changes 

#### Single Camera per Scene

#### Single Lights per Scene

#### Simplified Camera

#### Simplified Boundaries

## Optimizations

#### Quantized Geometry

#### Vertex Buffer Combining

#### Renderer rewite

## Examples cleanup
 


