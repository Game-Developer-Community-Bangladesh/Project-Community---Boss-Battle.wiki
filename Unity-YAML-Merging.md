**UnityYAMLMerge** is a tool that is shipped with the Unity Editor. It can be used to merge **scene** and **prefab** files stored in YAML format in a semantically correct way. If there is a conflict, it will open a standard merge tool for a 3-way merge where _BASE_, _LOCAL_ and _REMOTE_ will all have been preprocessed.

### Unity Project Setup

*   In the Unity project, go to Edit -&gt; Project Settings -&gt; Editor.
    
    *   Under Asset Serialization, **Mode** should be set to **Force Text**.
        
*   Go to Edit -&gt; Project Settings -&gt; Version Control
    
    *   **Mode** should be set to **Visible Meta Files**
        

### Git Config Setup

_**Note: These next steps need to be done once whenever you make a new Unity project. This step has been completed in SS2, so no need to do it again.**_

1.  In the project folder, go to the **.git folder** and open the `**config**` file with a text editor.
    
2.  Add the following lines.
    

```PlainText
[merge]
  tool = unityyamlmerge
[mergetool]
  keepBackup = false
[mergetool "unityyamlmerge"]
  trustExitCode = false
  cmd = 'C:\\Program Files\\Unity\\Hub\\Editor\\2022.3.14f1\\Editor\\Data\\Tools\\UnityYAMLMerge.exe' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"
```

\*\*\* This assumes everyone&#39;s Unity Editor is installed in the same location (C drive). Please make sure your Unity Editor is installed in the C drive. This issue will be fixed soon.

### Git Attribute Setup

_**Note: These next steps need to be done once whenever you make a new Unity project. This step has been completed in SS2, so no need to do it again.**_

*   Add the following lines to the `.gitattributes` file located in the root of your Unity project. To prevent git from trying to merge some types of files on its own by declaring them as binary files.
    

```PlainText
# UnityYAMLMerge
*.meta -text merge=unityyamlmerge diff
*.unity -text merge=unityyamlmerge diff
# warning: this will interact with terrains poorly
*.asset -text merge=unityyamlmerge diff
# uncomment the following line and store your terrains in a separate directory
# Assets/Terrains/*.asset binary
*.prefab -text merge=unityyamlmerge diff
*.mat -text merge=unityyamlmerge diff
*.anim -text merge=unityyamlmerge diff
*.controller -text merge=unityyamlmerge diff
*.overrideController -text merge=unityyamlmerge diff
*.physicMaterial -text merge=unityyamlmerge diff
*.physicsMaterial2D -text merge=unityyamlmerge diff
*.playable -text merge=unityyamlmerge diff
*.mask -text merge=unityyamlmerge diff
*.brush -text merge=unityyamlmerge diff
*.flare -text merge=unityyamlmerge diff
*.fontsettings -text merge=unityyamlmerge diff
*.guiskin -text merge=unityyamlmerge diff
*.giparams -text merge=unityyamlmerge diff
*.renderTexture -text merge=unityyamlmerge diff
*.spriteatlas -text merge=unityyamlmerge diff
*.terrainlayer -text merge=unityyamlmerge diff
*.mixer -text merge=unityyamlmerge diff
*.shadervariants -text merge=unityyamlmerge diff
```

\*\*\* There may be some changes to this section later on.

### Unity Smart Merge Setup

*   The fallback merge tool is only used for conflicts that need human input and cannot otherwise be resolved.
    
*   Download a fallback merge tool of your preference. We are using [Diff Merge](https://www.sourcegear.com/diffmerge/downloads.php). Make sure to install Diff Merge in the C drive.
    
*   You can configure _UnityYAMLMerge_ to use a merge tool of your choice. This is not required for Diff Merge.
    
*   Edit the file `mergespecfile.txt` (located in `C:\Program Files\Unity\Hub\Editor\[Your Editor Version]\Editor\Data\Tools`).
    
*   For example, to use KDiff3 as the merge tool, insert your editor&#39;s path in the following two lines:
    

```PlainText
unity use "%programs%/KDiff3/kdiff3.exe" "%l" "%r" "%b" "%d"
prefab use "%programs%/KDiff3/kdiff3.exe" "%l" "%r" "%b" "%d"
```

*   Add the following line at the beginning of the section &quot;Default fallbacks for unknown files. First tool found is used.&quot;.
    

```PlainText
* use "%programs%/KDiff3/kdiff3.exe" "%l" "%r" "%b" "%d"
```

Edit the paths to match those on your environment.

### Usage

![image](https://github.com/Game-Developer-Community-Bangladesh/Project-Community---Boss-Battle/assets/12670678/813b85cf-9322-4e9d-a1b9-305cb0678a77)

*   Conflicts can still be resolved manually by selecting the specified file from a branch as shown above.
    
*   To use **UnityYAMLMerge**, click on &quot;Open in command line&quot; and enter the command `git mergetool`.
    

![image](https://github.com/Game-Developer-Community-Bangladesh/Project-Community---Boss-Battle/assets/12670678/98186e65-a073-42c9-b866-220343fd171e)

*   It will show the conflicted files that it is trying to merge.
    

![image](https://github.com/Game-Developer-Community-Bangladesh/Project-Community---Boss-Battle/assets/12670678/9a6384f2-499b-40b8-9d3c-e0b93e983f8d)

*   Diff Merge will open for conflicts that need human input and cannot be resolved by UnityYAMLMerge.
    
*   You can choose which changes to keep, save the changes then close Diff Merge, close git bash.
    
*   Back in GitHub Desktop, click on &quot;Continue Merge&quot; and the merge is now complete.
    

### Expected Behavior

*   New additions to the same file will be retained in the merged file.
    
*   Newer commits changing the **same portion of a file** will **overwrite** older commit changes.
    
    *   For example, in a Scene, if Branch1 adds a new gameobject called Object1 and Branch2 adds a new gameobject called Object2. These two are separate and unrelated gameobjects in the Scene, so the scene will be merged and will contain both Object1 and Object2.
        
    *   However, if there was a change made to Object1 and in the latest commit another change was made to Object1, the newer commit changes will be saved.
        

Additional Links : [Unity - Manual: Smart merge (unity3d.com)](https://docs.unity3d.com/Manual/SmartMerge.html)