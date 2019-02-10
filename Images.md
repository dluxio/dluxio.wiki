# Images for STEEM and dlux posts.
Posting through dlux includes both traditional 16x9 rectangular images for all front ends, and 360 equirectangular images for portal preview images in VR on dlux.

## Capture Images
1. 16x9 Images can be captured inside an A-Frame scene by pressing `ctl-alt-s`
2. 360 Images can be captured inside an A-Frame scene by pressing `ctl-alt-shift-s`

## Upload Images
1. Drag and drop your images onto the IPFS uploader
2. Link the image to the hash in the asset manager

Traditional images can be used inside your projects. One thing to note is the engine prefers them in power of 2.

This means the resolution should be 2,4,8,16,32,64,128,256,512,1024,2048,etc...

Note the original resolution of your image and append it or a ratio of it to the file name.

Ex. image.jpg is 1000x600px, rename to image_1.6.jpg

Scale your image using Photoshop or something similar.

Ex. scale image_1.6.jpg to 1024x512px

Upload the photo to globalupload.io and get the hash.

Link the hash in the asset manager.

[Next: Videos](https://github.com/dluxio/dluxio/wiki/Videos)