### Use
`aframe-physics-system` by Don McCurdy ([GitHub Source](https://github.com/donmccurdy/aframe-physics-system)) is not used by default.

We recommend a nav mesh to restrict player movement because it allows use of glTF files with shapes more complex than primitive geometries, meaning your ground can be varied terrain, not just flat. Interaction with static and dynamic objects can be achieved with AABB Collider and SuperHands. If you need physics, keep reading.

To use the physics system, you myst define body types and shapes:
* `static-body` for the floor and walls
* `kinematic-body` for the camera rig (not required)
* `dynamic-body` for anything else that's moveable

Ideally, we would use a model for our world, which would have varied terrain in a glTF format as we do with `nav-mesh`. Set its body type to static and its shape to mesh. 
```html
<!-- World -->
<a-entity gltf-model="navmesh.gltf"
          static-body="shape: mesh"
          nav-mesh></a-entity
```
Each body has a shape. Unfortunately, "shape: mesh" is depreciated, and does not work with the `kinematic-body`. Therefore, complex shapes are not supported, only simple geometries, like ramps, boxes, and spheres, where shape typically doesn't need to be defined, and the default is auto.

The big drawback to using the physics system is you can't have varied terrain for the floor because shape: mesh is depreciated. If your scene has a flat floor and you want to use physics, here's how:

### Install
You will need:
* A-Frame
* A-Frame Extras
* A-Frame Physics System
* A-Frame Teleport Controls
```html
<head>
<script src="https://aframe.io/releases/0.8.2/aframe.min.js"></script>
<script src="https://rawgit.com/donmccurdy/aframe-extras/master/dist/aframe-extras.js"></script>
<script src="https://cdn.rawgit.com/donmccurdy/aframe-physics-system/v3.3.0/dist/aframe-physics-system.min.js"></script>
<script src="https://rawgit.com/fernandojsg/aframe-teleport-controls/master/dist/aframe-teleport-controls.min.js"></script>
</head>
```