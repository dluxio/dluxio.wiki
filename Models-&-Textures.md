Create models in Blender or other tools. Download them from poly.google.com or other services.

Online model converter: [https://blackthread.io/gltf-converter/](https://blackthread.io/gltf-converter/)

A-Frame recommends glTF, and supports the following:
* glTF `.gltf` or `.glb` https://aframe.io/docs/0.8.0/components/gltf-model.html
* Object `.obj` https://aframe.io/docs/0.8.0/components/obj-model.html
* Collada `.dae` https://aframe.io/docs/0.8.0/components/collada-model.html

A-Frame Extras includes additional THREE.js loaders which you may try to varying success:
* Filmbox `.fbx`  https://github.com/donmccurdy/aframe-extras/tree/master/src/loaders

Convert your glTF to glb here: https://glb-packer.glitch.me

View your model here: https://sandbox.babylonjs.com/

OBJ
-------------
Objects can use .MTL to define their material, including texture files. They may also use A-Frame's `material` component.

>Example 1
```html
 <a-assets>
    <a-asset-item id="window-obj" src="url..."></a-asset-item>
    <a-asset-item id="window-mtl" src="url..."></a-asset-item>
 </a-assets>

 <a-obj-model src="#window-obj" mtl="#window-mtl" material="transparent: true"></a-obj-model>
```
>Example 2
```html
 <a-assets>
    <a-asset-item id="tree" src="url..."></a-asset-item>
 </a-assets>

 <a-entity obj-model="obj:#tree" material="shader: flat; color: green; visible: false"></a-obj-model>
```
glTF ([GitHub Source](https://github.com/KhronosGroup/glTF-Sample-Models))
-------------
glTF contains a .bin for geometry and animation data. glTFs and can use texture files, but cannot use A-Frame's `material` property.

Learn more about using glTF with A-Frame: [https://aframe.io/docs/0.8.0/components/gltf-model.html](https://aframe.io/docs/0.8.0/components/gltf-model.html)

Textures
-------------
Texture files for both OBJ and glTF should be .jpg or .png with a resolution power of 2. This means the following are okay: 
* 1024x1024
* 1024x2048
* 512x512
* 2048x512
* 2x2 pairs tend to be most optimal.

Animation

https://github.com/donmccurdy/aframe-extras/tree/master/src/loaders#animation

Upload to GlobalUpload.io
--------------
To upload a model, change the extension to .txt and upload it to globalupload.io via the IPFS assets button in the dlux IDE.

Add the hash to the asset manager.

[glTF loader example](https://threejs.org/examples/#webgl_loader_gltf)

[Next: Audio](https://github.com/dluxio/dluxio/wiki/Audio)