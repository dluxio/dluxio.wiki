Assets are what your scene is built out of. They can take many forms, and we're going to cover the basics of using them on dlux.

The asset manager is a good place to load all your assets as it doesn't prevent the rest of the page from loading.

The asset manager looks like this:

‘’’<a-assets>
<a-asset-item id=“item” src=“url.goes.here” crossorigin=“anonymous”></a-asset-item>
</a-assets>’’’

Which handles loading. Use your assets in your scene by referencing their id:

‘’’<a-entity id=“thing” scr=“#item”></a-entity>’’’

[Next: Images](https://github.com/dluxio/dluxio/wiki/Images)