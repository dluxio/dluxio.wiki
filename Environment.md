# Setup an Environment
In a dlux A-Frame scene, open the inspector and select the "env" entity in the left side-bar.

It will open in the right side-bar, where you can change between presets, and set the scene dressing, floor appearance, colors, sky type, and lighting.

### Built In
Environment is built in to dlux boiler plates, select a preset and modify this line:
```html
<a-entity id="env" environment="preset: forest"></a-entity>
``` 
![A-Frame Environments](https://github.com/feiss/aframe-environment-component/raw/master/assets/aframeenvironment.gif?raw=true)
### Install
Install A-Frame Environment Component by Diego Goberna ([GitHub Source](https://github.com/feiss/aframe-environment-component))
```html
<head>

<script src="https://rawgit.com/feiss/aframe-environment-component/master/dist/aframe-environment-component.min.js"></script>

</head>
```
### Setup
Change the environment to any of the predefined ones
```html
<a-scene>

<a-entity id="env" environment="preset: forest"></a-entity>

</a-scene>
```
[Next: Navmesh](https://github.com/dluxio/dluxio/wiki/Navmesh)