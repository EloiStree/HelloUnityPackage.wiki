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

### Quick files
You can observer in the following image:
- License,
- ChangeLog,
- Documentation

![UnityManagerUI](https://docs.unity3d.com/uploads/Main/PackageManagerUI-DetailsPane.png)

We saw that we can create a documenation.
But what is License and change lo ?
### License 
Everything that you use on the web is licensed. 
Created by someone that has all the right to set the license he want.
- Do you share your work?
- Do you allow other to make money on your work?
- Do you allow other to modify your work?
- Do you allow them to not credit you?

You can hire a lawyer to write all the documentation of your license.    
That don't protect you from people ignoring it...🤬   
But that allow you to make a lawsuit if it is not respected 💲.    

That how the WinRar business models works.  
You can use unlimited license.  
But for company, it is important to have license respected to avoid lawsuit, so they buy the product.
While the users make the publicity of the product for free.  

But I suppose you don't have the time and the money to hire a lawyer ⏰ ?
That why some website are specilized in having license pattern to copy past the basic of your will.

For example: https://creativecommons.org/choose/ 
[![Creative Commons](https://image.slidesharecdn.com/20191020cccert3licenceanatomy-191021111612/95/anatomy-of-a-creative-commons-cc-licence-10-638.jpg?cb=1572617547)](https://creativecommons.org/choose/)  

So in in your package, create at least at file `license.md` that has a link to a creative commons description.
 

### ChangeLog

Users that will use your package usually want to be keep updated on what you did recently when you push an update.
They could look at the commit. But your repository could be private or the user could not be aware of what is git.

So to keep your users updated, you should create a file name `changelog.md` in your package.
And try to keep it updated for the community.


That look like this inside:
``` md
# Change Log: New on "I love Patato" package
Find here the news on the Patato package that allows you to spawn Patato.

## 1.0.0 - 2020-05-31
### I love Patato Spawner Official V 1.0.0
- We tested the package a lot's it is release ready. 
- Please enjoy our Patato spawner

## 0.1.0 - 2020-05-30
### Nice we are almost ready
- We clean the project it is working well but it is not finish.
- We optimise the patato spawner with a pool

## 0.0.1 - 2020-05-27
### First version of the spawner
- you can now spawn low poly patato
- you can destroy the patatos in the scene

## 0.0.1 - 2020-05-27
### Project Init
- add license
- add changelog
- add readme
- add some basic assets
```



### Versioning

> Humm... In several place in the doc there is some version field V0.0.0 🧐, How does it works ? 
 
You can read about that here for Unity:   
https://docs.unity3d.com/Manual/upm-semver.html

It usually means: V M.m.p  
- M Major change occurred, the package changed heavily
- m minor change occurred, almost the same package that before but we change some stuffs
- p patch change occurred, we fixed some bug and change some code but that should not affect your project.


----------------------------
# Hope, the mini-tutorial helps you
Feel free to tag me on [Discord](https://eloistree.page.link/discord), if you want to help me or request some doc change.
