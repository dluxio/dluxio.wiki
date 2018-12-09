On the far left navigation panel, click on `public/post.html`

Scroll down to around line 350 and you should see the tags `<body>` and `<a-scene>`. This is where your vr scene begins. 

XR scenes are built using A-Frame HTML tags that act as a wrapper for THREE.js, a JavaScript library for making 3D websites. [https://aframe.io/docs/0.8.0/introduction/](https://aframe.io/docs/0.8.0/introduction/)

1. Find `<a-assets>` and add an item you've uploaded to IPFS as a child
```html
<a-assets>
  <a-asset-item id="splash" src="https://ipfs.io/ipfs/QmQM1T6kbDnSwFVfx41SL2ndXFHLaWTe4WT7JTk5fpE4cC"></a-asset-item>
</a-assets>
```
![image.png](https://ipfs.busy.org/ipfs/QmdPebfSB7BGNyxMwtQpZe6aELPWefuue6n4mDow2fEWu7)

2. Place the image in front of the spawn point using `<a-image>`
```html
<a-scene>
  
  <a-assets>
    <a-asset-item id="splash" src="https://ipfs.io/ipfs/QmQM1T6kbDnSwFVfx41SL2ndXFHLaWTe4WT7JTk5fpE4cC"></a-asset-item>
  </a-assets>

  <a-image src="#splash"position="0 1.6 -2" ></a-image>

</a-scene>
```
![image.png](https://ipfs.busy.org/ipfs/QmfWZaXXVpZ1zrthgwWb8Cxot52NiTvfFBURXCZDi5FDhb)

3. Click `Refresh App` to see your changes reflected in the preview on the right side of the screen.

> _If you don't see the `Refresh App` button, click `Show Live`, then in the URL bar, add `/build.html` to the path and press Enter to load the dlux IDE._

[Next: Inspector & Preview](https://github.com/dluxio/dluxio/wiki/Inspector-&-Preview)