### Install
To setup the player rig, we will need:
* Pathfinding in A-Frame Extras by Don McCurdy ([GitHub Source](https://github.com/donmccurdy/aframe-extras/tree/master/src/pathfinding))
* Controls in A-Frame Extras by Don McCurdy ([GitHub Source](https://github.com/donmccurdy/aframe-extras/tree/master/src/controls))
* A-Frame Teleport Controls by Fernando Serrano ([GitHub Source](https://github.com/fernandojsg/aframe-teleport-controls))
* Networked A-Frame
```html
<html>
<head>
<script src="https://rawgit.com/donmccurdy/aframe-extras/master/dist/aframe-extras.js"></script>
<script src="https://rawgit.com/fernandojsg/aframe-teleport-controls/master/dist/aframe-teleport-controls.min.js"></script>
</head>
```
### Setup
You can think of the rig as a body that moves throughout the world, and our camera as the head for that body.

1. Use `movement-controls` to do the heavy lifting: Collection of locomotion controls, which can switch between input devices as they become active. Automatically includes the following components:
    * keyboard-controls: WASD + arrow controls for movement, and more.
    * touch-controls: Touch screen (or Cardboard button) to move forward.
    * gamepad-controls: Gamepad-based rotation and movement.
    * trackpad-controls: Trackpad-based movement.

2. Use `nav-mesh` to constrain movement of the player
```html
<body>
<a-scene>
  <a-entity gltf-model="navmesh.gltf" nav-mesh></a-entity>
  <a-entity id="rig"
      position="0 0 0"
      movement-controls="constrainToNavMesh: true">
    <a-entity camera
        position="0 1.6 0"
        look-controls="pointerLockEnabled: true">
      <a-cursor nav-pointer
          raycaster="objects: [nav-mesh]">
      </a-cursor>
    </a-entity>
  </a-entity>
</a-scene>
</body>
</html>
```
3. Add support for controllers for Oculus Rift, HTC Vive, and Gear VR with `laser-controls` and `teleport-controls`
```html
<body>
<a-scene>
  <a-entity id="rig"
      position="0 0 0"
      movement-controls="constrainToNavMesh: true">
    <a-entity camera
        position="0 1.6 0"
        look-controls="pointerLockEnabled: true">
      <a-cursor nav-pointer
          raycaster="objects: [nav-mesh]"></a-cursor>
    </a-entity>
    <a-entity laser-controls="hand: left;"
      teleport-controls="button: trigger; collision-entities: [nav-mesh]; cameraRig: #rig; teleportOrigin: [camera];">
    </a-entity>
    <a-entity laser-controls="hand: right;"
      teleport-controls="button: trigger; collision-entities: [nav-mesh]; cameraRig: #rig; teleportOrigin: [camera];" >
    </a-entity>
  </a-entity>
</a-scene>
</body>
</html>
```
4. Include script for `nav-pointer`
```html
<body>
<a-scene>
  <a-entity id="rig"
      position="0 0 0"
      movement-controls="constrainToNavMesh: true">
    <a-entity camera
        position="0 1.6 0"
        look-controls="pointerLockEnabled: true">
      <a-cursor nav-pointer
          raycaster="objects: [nav-mesh]"></a-cursor>
    </a-entity>
    <a-entity laser-controls="hand: left;"
      teleport-controls="button: trigger; collision-entities: [nav-mesh]; cameraRig: #rig; teleportOrigin: [camera];">
    </a-entity>
    <a-entity laser-controls="hand: right;"
      teleport-controls="button: trigger; collision-entities: [nav-mesh]; cameraRig: #rig; teleportOrigin: [camera];" >
    </a-entity>
  </a-entity>
</a-scene>
</body>
</html>
```

[Next: Navmesh](https://github.com/dluxio/dluxio/wiki/Navmesh)