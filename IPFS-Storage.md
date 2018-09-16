All assets used to build your experiences get stored on the distributed interplanetary file system. We've made this as simple as possible for the time being by leveraging globalupload.io inside the dlux IDE on Glitch.

We recommend creating a globalupload.io account so you can keep track of all your assets and recall the hash easily. 

To access the uploader, click the `IPFS assets` button, then Sign up. Create an account before uploading.

If you don't see the IPFS Assets button, click Show Live. In the URL bar, add "/build.html" to the path and press Enter to load you into the dlux IDE.

Once you're logged into your account, begin uploading images (power of 2), models (obj renamed to txt), and other assets your scene may have.

5. Upload Assets to IPFS by clicking `IPFS assets` in the top left.
   I highly recommend you sign up for this free service to keep track of your uploads. Use the drag and drop UI to upload assets to IPFS. Click the IPFS button on the asset to view it.
![IPFS.jpg](https://ipfs.busy.org/ipfs/Qmew87jQwvUatwUoFXjqstRcvd8EitFZs7bz4JrYSYacjj)
![image.png](https://ipfs.busy.org/ipfs/QmY7Mq856ZF6C31zQqqxgqabChoYkK7EUMY9XA9mKpfWjz)
6. Copy the ipfs url and use it to add `<a-asset-item id="splash" src="https://ipfs.io/ipfs/QmQM1T6kbDnSwFVfx41SL2ndXFHLaWTe4WT7JTk5fpE4cC"></a-asset-item>` as a child of `<a-assets>` on line 363 of `post.html`. 
![image.png](https://ipfs.busy.org/ipfs/QmdPebfSB7BGNyxMwtQpZe6aELPWefuue6n4mDow2fEWu7)


[Next: Update Your App](https://github.com/dluxio/dluxio/wiki/Update-Your-App)