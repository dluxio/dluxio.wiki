dlux brings dApps as content. This brings a few interesting possibilities and one is "inception apps". If you are here reading this it's very likely you are more technically adept than most... dlux encourages you to share your skills. The following is API to allow users of your dApp to request to post new content to dlux. 

Triggering the following code from the XR container will prompt the dApp user to make a steem post.
```
window.parent.postMessage({
            'func': 'advPost',
            'message': postData
          }, "*");
```
```
var postData = {
          title: title, //required
          body: body, //required
          permlink: permLink, //optional: will autogenerate if not supplied
          parentAuthor: '', //optional: make comments
          parentPermlink: '', //optional: make comments | change categories
          beneficiaries: {disregardfiat:1000, markegiles:1000}, //optional: incentivize yourself. (Max 3000)
          customJSON: JSON.stringify({
            tags: otherTags, // you are responsible for tags
            subApp: 'SuperCraftLoader/v0.1', //name the application that will be posted
            xr: false, //if you'd like the XR interface or 
            vrHash: 'QmbDb84sAVJYYw7qHFwiX88QRswWu8d7sf4Wr5sYWHSzJZ', //an ar or vr hash must be specified
            appSpecificData: userVar //anything else needed to make the dApp work
          }),
        }
```
On the user's side a few items will be added to this data, such as the dlux main app and dlux beneficiary information as well as an "attorney" so users will be able to see which users dApp helped them make a this post.