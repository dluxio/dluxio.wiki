Create models in Blender or other tools. Download them from poly.google.com or other services.

All models should be .OBJ or .glTF.

Objects can use .MTL for texture files

```html
 <a-assets>
    <a-asset-item id="obj" src="url..."></a-asset-item>
    <a-asset-item id="mtl" src="url..."></a-asset-item>
 </a-assets>

 <a-obj-model src="#obj" mtl="#mtl"></a-obj-model>
```
Or use the A-Frame `material` component
```html
<a-entity obj-model="obj:#tree" material="shader: flat; color: green"></a-obj-model>
```

glTF can use .MTL for texture files.

Texture files should be .jpg or .png and the resolution should be power of 2.

To upload a model, change the extension to .txt and upload it to globalupload.io via the IPFS assets button in the dlux IDE.

Add the hash to the asset manager.

[glTF loader example](https://threejs.org/examples/#webgl_loader_gltf)

[Next: Audio](https://github.com/dluxio/dluxio/wiki/Audio)