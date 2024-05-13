# What is a Unity meta file? [Article](https://unityatscale.com/unity-meta-file-guide/faq/#what-is-a-unity-meta-file)

The Unity Editor creates meta files to track the identity and settings of every Asset in your project.

Meta files are named after the Asset they are associated with. For instance, a texture Asset with the filename `Explosion.png` would have a meta file named `Explosion.png.meta`

![image](https://github.com/Game-Developer-Community-Bangladesh/Project-Community---Boss-Battle/assets/12670678/26060b81-ced1-4343-9363-2ddbfcbb515c)


### What is a Unity GUID?

The Unity Editor uses 32-digit hexadecimal strings called Globally Unique Identifiers (GUIDs) to identify Assets within a project.

Each Asset is assigned a GUID which is stored in that Asset’s .meta file. A Unity GUID looks something like this `de9a32f15f2628044842629a83d3d974`

Unity uses GUIDs to track references between Assets. If an Asset’s GUID changes, all references to that GUID will become broken.

![image](https://github.com/Game-Developer-Community-Bangladesh/Project-Community---Boss-Battle/assets/12670678/1124ebaa-eec4-4dca-9b3f-ff604636b5bc)


### Should I add Unity’s meta files to version control?

Yes. Unity’s `.meta` files form a critical part of your project and hence should be committed to your Version Control System.

# Common Issues

### What causes ‘The referenced script (Unknown) on this Behavior is missing!’ error message in Unity?

The Unity Editor shows this message when you enter **Play** mode in a project containing a broken reference to a Script Asset.

![image](https://github.com/Game-Developer-Community-Bangladesh/Project-Community---Boss-Battle/assets/12670678/2064b273-62c2-43bf-8c3c-f4e2e0271d09)

This usually means that the Script Asset has been deleted or its GUID has been inadvertently changed.

This occurs when:

1\. Submitting new asset without meta file

2\. Unpaired asset/meta file

*   Submitted meta file without submitting asset.
    
*   Deleted asset without deleting meta file.
    
*   Deleted meta file without deleting asset.
    

3\. Manually copied asset + meta file to new location

4\. Moved asset but left old file in source control

5\. Empty folders generating meta files

# Solution

#### How to Avoid Broken References/.meta file issue in Unity Projects

1.  Prefer modifying Assets in place over deleting and recreating them.
    
2.  If you accidentally delete an Asset, don’t recreate it manually.
    
3.  Prefer using the Unity Editor creating, moving, renaming and deleting Assets.
    
4.  If you must change an Asset outside Unity, make sure you close the Unity Editor while you do so
    
5.  Be extra careful when renaming files
    
6.  Be sure to add meta file in source control when new asset is added
    
7.  Use tool to detect missing .meta file when pushing to any source control
    
8.  If still found the missing .meta file or dangling .meta file, fix the .meta file immediately