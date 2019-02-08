Sketchup is an incredibly powerful tool to quickly make very good looking models. By using the glTF Export extension, it even gives you a single file embedded glTF.

Use Sketchup for Free! Download Sketchup 2017 Make [here](https://www.sketchup.com/download/make)

**Note we recommend 2017 Make as a free option because it has access to Sketchup's Extension Warehouse, allowing you to install the [glTF Export](https://extensions.sketchup.com/en/content/gltf-exporter) extension (free) to make embedded glTF models. The basic online modeler (free) does not export 3D models, you must purchase Shop or Pro to access the advanced online modeler for that functionality.*

Once you finish your model, use the glTF Export extension to create a glTF model. Change the extension to .txt if uploading to IPFS.

If you intend to use a nav-mesh (recommended for good performance), a good workflow is to duplicate the project, and delete everything except the floor, or a simplified geometry of the floor. Export that out as a glTF (no textures, color only) as well.

Next you will use the A-Frame Inspector and Recast Plugin to generate the nav-mesh from your simplified floor geometry. Currently the plug works with an earlier version of A-Frame, remix this Glitch and upload your model to generate a navmesh.gltf file. Change the extension to .txt if uploading to IPFS.

You now have your model (visible) and navmesh (hidden) to setup your scene.

If you're using physics for something like a racing game, and the models will just be static bodies to run into, then a navmesh is not necessary. Export your models and set their type to static-body