Welcome to the 2019_01_25_HelloUnityPackageToolbox wiki!
---------------- 
# Daft: taking note
Manual: https://docs.unity3d.com/Packages/com.unity.package-manager-ui@1.8/manual/index.html   
- https://docs.unity3d.com/2020.2/Documentation/Manual/upm-concepts.html
- UI doc: https://docs.unity3d.com/2020.2/Documentation/Manual/upm-ui-details.html
Blog: https://blogs.unity3d.com/2018/05/04/project-management-is-evolving-unity-package-manager-overview/   
Manifest: https://docs.unity3d.com/Packages/com.unity.package-manager-ui@1.8/manual/index.html#PackManManifestsPackage
## Using GitHub
- Forum https://forum.unity.com/forums/package-manager.150/
  -  GitHub: https://forum.unity.com/threads/git-support-on-package-manager.573673/


> [Rizy](https://forum.unity.com/threads/git-support-on-package-manager.573673/#post-3817891)
Figured it out, syntax is:
"PackageName": "https://YourGitHost.com/UserName/RepoName.git",
or if you need specific branch, use:
"PackageName": "https://YourGitHost.com/UserName/RepoName.git#BranchName",

## Introduction & FAQ
- https://forum.unity.com/threads/unity-package-manager-introduction-faq.528142/

![](https://docs.unity3d.com/Packages/com.unity.package-manager-ui@1.8/manual/Images/PackageManagerUI-PackageStructure.png)


https://docs.unity3d.com/Packages/com.unity.package-manager-ui@1.8/manual/index.html#PackManManifestsPackage

  
``` json
{
    "name": "com.unity.package-4",
    "displayName": "Package Number 4",
    "version": "2.5.1",
    "unity": "2018.1",
    "description": "This package provides X, Y, and Z. \n\nTo find out more, click the \"View Documentation\" link.",
    "keywords": ["key X", "key Y", "key Z"],
    "category": "Controllers",
    "dependencies": {
        "com.unity.package-1": "1.0.0",
        "com.unity.package-2": "2.0.0",
        "com.unity.package-3": "3.0.0"
    }
}  
```  


---------------------
## Draft note
- access asset in package by script: https://docs.unity3d.com/2020.2/Documentation/Manual/upm-assets.html
- Dependencies: https://docs.unity3d.com/2020.2/Documentation/Manual/upm-embed.html
- Git Install doc: https://git-scm.com/
- Access protocole: https://docs.unity3d.com/2020.2/Documentation/Manual/upm-git.html
- If you want you own Package Manager server: https://docs.unity3d.com/2020.2/Documentation/Manual/upm-scoped.html

dd
- Create your package: https://docs.unity3d.com/2020.2/Documentation/Manual/CustomPackages.html
  - 
- Test Package: https://docs.unity3d.com/2020.2/Documentation/Manual/cus-tests.html
- Inside mansifest and package: https://docs.unity3d.com/2020.2/Documentation/Manual/upm-manifestPkg.html
- Versioning nomenclature documentation: https://docs.unity3d.com/2020.2/Documentation/Manual/upm-semver.html