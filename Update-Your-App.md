On the far left navigation panel, click on `_public_/post.html`

Scroll down to around line 350 and you should see the tags `<body>` and `<a-scene>`. This is where your vr scene begins. You build the scene using A-Frame HTML tags which are a wrapper for THREE.js, a JavaScript library for making 3D websites.

Find `<a-assets>` and add an item you've uploaded to IPFS as a child.

`<a-assets>` 
`<a-asset-item id="myImage" src="https://ipfs.io/ipfs/QmQM1T6kbDnSwFVfx41SL2ndXFHLaWTe4WT7JTk5fpE4cC"></a-asset-item>` 
`</a-assets>`

Click `Update App` to see your changes reflected in the preview on the right side of the screen.

> _If you don't see the `IPFS assets` button, click `Show Live`, then in the URL bar, add `/build.html` to the path and press Enter to load the dlux IDE._

[Next: Preview & Inspector](https://github.com/dluxio/dluxio/wiki/Preview-&-Inspector)