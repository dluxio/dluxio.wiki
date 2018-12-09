Click on your app (right window) to select it.

You can crack it open and look under the hood anytime by pressing:

 `Ctl` + `Alt` + `I`

This is called the Inspector, and it is an extremely powerful tool for looking at your scene in 3D.

You can use it edit your scene, place objects, rotate them, etc.

**Currently there is no automated way to save these changes, so you must transpose the information from the Inspector on the right to the code panel on the left.**

Changes made on the left side will not appear in the right side until you click `Update App`. This reloads the app with any fresh changes from the code panel, and destroys any changes you've made via the Inspector, so only do this after transposing all information you want to keep.

1. Click in the VR app and press `Ctl` + `Alt` + `I` to open the inspector.

2. Use the movement arrows and controls to place your item.

3. Copy the attributes from the inspector to the `<a-image>` tag, such as `position="2 2 2" rotation="90 180 0"`

4. Paste or transpose the attributes into the code panel. Double check you copied everything over!

5. Once you've transposed all relevant data, press `Refresh App` - remember, this will destroy work done in the Inspector!

![image.png](https://ipfs.busy.org/ipfs/Qmba3cNe49NUFgmC7SoRBeagGPvckjPX4ph76NqsvdXqcw)

6. Visit and test your app from multiple devices or tabs to test network features and VR controls.

![image.png](https://ipfs.busy.org/ipfs/QmWJBBY8bwZPBADKYyb9zK3BFzdjtMAqh5LG4Zn7q9ZWJZ)

Once you're happy with how your app is working, you need to generate the preview so others know what they're clicking on.

For the blog, you need a traditional preview image, and for the portal inside dlux that goes to your experience, you need a 360 preview image.

1. Take a 16x9 traditional photo for the Steem blog entry by pressing `Ctl` + `Alt` + `S`

2. Take a 360 photo for the portal preview by pressing `Ctl` + `Alt` + `Shift` + `S`

3. Upload both photos to [IPFS](https://github.com/dluxio/dluxio/wiki/IPFS-Storage)

Now that you've finished uploading all your assets and previews, you need to upload the code for your scene.

1. Click `Download Post to Upload` at the top of the IDE

2. Upload `your_scene.txt` to [IPFS](https://github.com/dluxio/dluxio/wiki/IPFS-Storage)

You're finally ready to publish your app!

[Next: Publish Your dApp](https://github.com/dluxio/dluxio/wiki/Publish-Your-dApp)