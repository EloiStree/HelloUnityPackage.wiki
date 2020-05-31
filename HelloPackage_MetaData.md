Hello 👋.    
If you are here, I start from the principle that you read the [main tutorial for beginner](home)

----------------------------------------

🚧 Under construction, sorry for the spelling 🚨

----------------------------------------

If you look at what are the full possibilities of the package.json format:
[Question: what is the full format of package.json?](https://github.com/EloiStree/2019_01_30_HelloUnityPackageToolbox/issues/7)

You will observe that there are two interesting possibilities:
- Repository: Not really useful un <2020 version but cool for refering to your hosting git
```
 "repository": {
    "footprint": "e66202d4c6187ece88310a61e0f744be1ee340b2",
    "type": "git",
    "url": "https://github.com/Unity-Technologies/com.autodesk.fbx.git",
    "revision": "acf0666333735d1d1262aa3b82c119537e5ff753"
  }
```
- Samples

```
  "samples": [
    {
      "displayName": "Cinemachine Example Scenes",
      "description": "Sample scenes illustrating various ways to use Cinemachine",
      "path": "Samples~/Cinemachine Example Scenes"
    }
  ]
```

### Samples
The Samples is a folder where you can store your demo for the users of your package.  
The doc request you to name it `"Samples/"`  

If you want several demo you can structure your project like this:  
`Samples/LowPolyVersion/[Put the assets in the folder with demo scene]`  
`Samples/HightPolyVersion/[Put the assets in the folder with demo scene]`  

In `package.json`  
``` json
//Code front
  "samples": [
    {
      "displayName": "Low Poly version",
      "description": "Find a low poly version of the package assets",
      "path": "Samples/LowPolyVersion"
    }
    {
      "displayName": "Hight Poly version",
      "description": "Find a hight poly version of the package assets",
      "path": "Samples/HightPolyVersion"
    }
  ],
//Code behind
```
### Ok but what is the little wave '~'  
In Unity, you can hide a folder by using the '~'.  
[Does the assets finish in the project, if the folder is hidden by ~ ?](https://github.com/EloiStree/2019_01_30_HelloUnityPackageToolbox/issues/24)  
I need to check that. But I did not test yet.  

At least it allows to hide the sample to the user until he request it for better readability of your package.  



### Documentation
If you want, you can/should put some documentation in your project.
Just by creating a folder (hidden or not) like this:
- `Documentation~/be.eloistree.mypackagename.md`  
- `Documentation~/home.md`
- `Documentation~/...`
Can be very useful if you want to help the user have documentation without internet connection.

PS: You can use sub-modules to split the git with the code and the git with the documentation.
See [tips and tricks](https://github.com/EloiStree/2019_01_30_HelloUnityPackageToolbox/wiki/HelloPackage_TipsAndTricks)


