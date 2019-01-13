Create models in Blender or other tools. Download them from poly.google.com or other services.

All models should be .OBJ or .glTF ([GitHub Source]((https://github.com/KhronosGroup/glTF-Sample-Models)).

Objects can use .MTL for texture files as well as A-Frame's `material` component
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

glTF can use .MTL for texture files.

Texture files should be .jpg or .png and the resolution should be power of 2.

Learn about glTF: [https://aframe.io/docs/0.8.0/components/gltf-model.html](https://aframe.io/docs/0.8.0/components/gltf-model.html)

Upload
--------------
To upload a model, change the extension to .txt and upload it to globalupload.io via the IPFS assets button in the dlux IDE.

Add the hash to the asset manager.

[glTF loader example](https://threejs.org/examples/#webgl_loader_gltf)

[Next: Audio](https://github.com/dluxio/dluxio/wiki/Audio)