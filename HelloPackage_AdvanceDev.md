🚧 Under construction, sorry for the spelling 

------------------------

# The big lines
This tutorial is for programmer that want to know how to make a core package that is demonstrated in a second package.
- The core package has only the necessary code, meta files, a minimum of assets.  
- The demo package has unnecessary script and plenty of assets: texture, mesh, music...  

 If you did not do the basic tutorial. Stop here 🚨!  
[Hello Pacakage new user tutorial](https://eloistree.page.link/hellopackage)


As I build this tutorial around a workshop call "Magic Doors".  
In the context, you can reference to a room pattern to put in highlight your demo scene.  
  
   
If you do it, you can fork the ["The Magic Doors"](https://github.com/EloiStree/2020_05_28_TheMagicDoors) project and build a endless portfolio of your tools. _(A tutorial more precise about that will be crafted later when the project is more stable)_.  
  
Ok, let's code that.  


# The developer way
## Links:
- [Magic Doors Room Patterns](https://github.com/EloiStree/2020_05_28_MagicDoorsRoomPattern)
- [Magic Doors full project](https://github.com/EloiStree/2020_05_28_TheMagicDoors)
  - [Magic Doors Core/Loader](https://gitlab.com/eloistree/2020_05_28_MagicDoorsCore.git)
- Demo 
  - Radio: 
    - [be.eloistree.radiocomments](https://github.com/EloiStree/2020_06_16_RadioComments.git)
    - [be.eloistree.radiocommentsdemo](https://github.com/EloiStree/2020_06_16_RadioCommentsRoomDemo.git) 
    - [be.eloistree.magicdoorsroompattern](https://github.com/EloiStree/2020_05_28_MagicDoorsRoomPattern.git)   
  - Laser: 
    - [be.eloistree.justlasers](https://gitlab.com/eloistree/2019_01_23_justlasers)
    - [be.eloistree.roomlasersdemo](https://github.com/EloiStree/2020_06_15_EloiMagicDoorJustLasersDemo) 
    - [be.eloistree.magicdoorsroompattern](https://github.com/EloiStree/2020_05_28_MagicDoorsRoomPattern.git)   


Add this to your manifest to test the demo:  

`"be.eloistree.radiocomments":"https://github.com/EloiStree/2020_06_16_RadioComments.git",`  
`"be.eloistree.radiocommentsdemo":"https://github.com/EloiStree/2020_06_16_RadioCommentsRoomDemo.git",`  
`"be.eloistree.magicdoorsroompattern":"https://github.com/EloiStree/2020_05_28_MagicDoorsRoomPattern.git",`  
## Tutorials step-by-step
[![Youtube Video](http://img.youtube.com/vi/t4G4xLq3kn8/maxresdefault.jpg)](https://www.youtube.com/watch?v=t4G4xLq3kn8)  
Let's start by doing a tool:  
- [Create repositories](https://youtu.be/t4G4xLq3kn8?t=37)
- [Create package.json for boths repositories](https://youtu.be/t4G4xLq3kn8?t=240)
- [Check that git is install and in window environment path](https://youtu.be/t4G4xLq3kn8?t=450)
- [Clone both git: pack & demo](https://youtu.be/t4G4xLq3kn8?t=481)
- [Create assemblies: Runtime & Editor](https://youtu.be/t4G4xLq3kn8?t=750)
  - [Config editor](https://youtu.be/t4G4xLq3kn8?t=748)
- [Create the code, assets & scene](https://youtu.be/t4G4xLq3kn8?t=797)
  - [Start creating scripts](https://youtu.be/t4G4xLq3kn8?t=1037)
  - [Do prefab of the radio](https://youtu.be/t4G4xLq3kn8?t=3004)
  - [Do a editor script for the example](https://youtu.be/t4G4xLq3kn8?t=3309)
  - Update current version on Git
  - [Create a license.md](https://youtu.be/t4G4xLq3kn8?t=3518)
  - [Put the copy past text to help future user in the readme.md](https://youtu.be/t4G4xLq3kn8?t=3745)
  - [Pull online modification](https://youtu.be/t4G4xLq3kn8?t=3877)
  - [Import the package in a project to test if all is alright](https://youtu.be/t4G4xLq3kn8?t=3920)
  - [You don't have sample import, let's do one](https://youtu.be/t4G4xLq3kn8?t=4001)
  - [Add an import button/sample in the package](https://youtu.be/t4G4xLq3kn8?t=4240)
  - [Remove Locker to update the package](https://youtu.be/t4G4xLq3kn8?t=4384)
  - [Create a changelog and the document folder](https://youtu.be/t4G4xLq3kn8?t=4463)
  -  [Realized that your miss a "," in the json > Fix it](https://youtu.be/t4G4xLq3kn8?t=4698)
  - [Remove Locker to update the package](https://youtu.be/t4G4xLq3kn8?t=4689)
  - [Show what the license, changelog and document are used for](https://youtu.be/t4G4xLq3kn8?t=4886)
- [Show how to use the package of radio in project](https://youtu.be/t4G4xLq3kn8?t=4950)

The package is done, let's start to work on the demo package: 
- [Start part 2](https://youtu.be/t4G4xLq3kn8?t=5073)
- [Find a 3D asset with CC license for the video](https://youtu.be/t4G4xLq3kn8?t=5230)
- [Set the mesh in the prefab of the tool in demo](https://youtu.be/t4G4xLq3kn8?t=5493)
- [Adapt the tool prefab to the mesh](https://youtu.be/t4G4xLq3kn8?t=5526)
- [Make a ready to use fake hand prefab](https://youtu.be/t4G4xLq3kn8?t=5644)

Now the package demo start to be ready, let's add the magic door part of the project  
- [Let's start](https://youtu.be/t4G4xLq3kn8?t=5791)
- [Import Room Pattern](https://youtu.be/t4G4xLq3kn8?t=5814)
- [Create dependence in the package demo to room pattern](https://youtu.be/t4G4xLq3kn8?t=5845)
- [Import the room prefab as pattern](https://youtu.be/t4G4xLq3kn8?t=5895)
-  [Adjust the radio in the room](https://youtu.be/t4G4xLq3kn8?t=5933)
- [Adjust the mesh and realizing that it is compose of hundred of meshes and material (144 drawcalls)](https://youtu.be/t4G4xLq3kn8?t=6152)
  - [Attempt to clean the mesh & stop trying](https://youtu.be/t4G4xLq3kn8?t=6260)
- [Finish pivot and prefab state](https://youtu.be/t4G4xLq3kn8?t=6626)
- [Create the resources folder for auto loading](https://youtu.be/t4G4xLq3kn8?t=6702) 
- [Format and create the room prefab](https://youtu.be/t4G4xLq3kn8?t=6756)
- [Create an animation to attract the developer on what to look and how to use the tool](https://youtu.be/t4G4xLq3kn8?t=6824)
- [Give personal name for the developer folder 'MagicDoorDeveloperDemo'](https://youtu.be/t4G4xLq3kn8?t=7034)
- [Push the modifications online](https://youtu.be/t4G4xLq3kn8?t=7156)
-[Update the read me of the project for user to be able to copy past the tool in their projects](https://youtu.be/t4G4xLq3kn8?t=7243)
- [**Demo Anim and packages ready**](https://youtu.be/t4G4xLq3kn8?t=7511)
- [Display the magic room project state](https://www.youtube.com/watch?v=t4G4xLq3kn8)
- [Show how to integrate the package to Magic Doors Project](https://youtu.be/t4G4xLq3kn8?t=7698)
  - [Add the links to manifest](https://youtu.be/t4G4xLq3kn8?t=7857)
  - [Set up the rooms](https://youtu.be/t4G4xLq3kn8?t=8013)
  - [Demo of the tool in runtime](https://youtu.be/t4G4xLq3kn8?t=8049)
  - [Set the VR hand/controller with the TagScript as example](https://youtu.be/t4G4xLq3kn8?t=8129)
- ([Small demo of how to create a script in the demo package while the manifest load](https://youtu.be/t4G4xLq3kn8?t=8296))
- [Rage on Oculus API](https://youtu.be/t4G4xLq3kn8?t=8366)

-----------------

# In Resume
## Create a core toolbox in a quarantine project 
0. Create a Quarantine project
1. Create the Git on a host
2. Copy the Git in the Assets folder
3. Create a package.json to identify the package as a package
4. Create a Runtime and Editor Folder with assemblies (See [Dev & Pack](https://github.com/EloiStree/2019_01_30_HelloUnityPackageToolbox/wiki/HelloPackage_AdvanceForDevelopers))
5. Link the editor to the runtime assembly
6. Create the meta file of License.md
7. Create the tool you schedule to design
8. Create Sample folder with a scene in it
9. Add the sample folder to the package.json

## Create a full demo toolbox
1. Create the Git on a host
2. Copy the Git in the Assets folder of your Quarantine project
3. Create a package.json to identify the package as a package
4. Create a Runtime and Editor Folder with assemblies (if needed) (See [Dev & Pack](https://github.com/EloiStree/2019_01_30_HelloUnityPackageToolbox/wiki/HelloPackage_AdvanceForDevelopers))
5. Link the editor to the runtime assembly
6. Create the meta file of License.md
7. In the package.json create a dependency to:
   - Your previous package
   - The package room pattern of the Magic Doors project.
7. Create a full understandable demo with heavy files authorized
8. Create Sample folder with a scene in it
9. Add the sample folder to the package.json
### Magic Door specific
1. You can create a repository "Resources/MyPackageFolderRoomsPrefab/ in your demo toolbox prefab
2. Drop your room prefab  in this folder based on the given pattern in the ["Room Pattern"](https://github.com/EloiStree/2020_05_28_MagicDoorsRoomPattern) Package (Reminder 3x3x3m meter with a 2x1m door with the pivot at the bot middle of the door.)
3. Fork the [Magic Doors Project](https://github.com/EloiStree/2020_05_28_TheMagicDoors) 

## Share it. 
When you want to share the project, Share the core project if the guy know who to use your code.
And the share project plus the demo git links if the guy want an use example.

