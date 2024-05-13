# Animation Implementation

*   If animation came from, I Clone need, CC/CI importer plugin for unity needs to be installed...
    
*   Root transform position/rotation must be modified to animation working properly
    
*   If both animations are humanoid, it is not necessary to apply same avatar definition to both animations. different animation avatar works... (if error difference between bone mismatch is low)
    
*   If animation retargeting has error, try enabling DOF in avatar definition
    
*   Enable foot IK in animation controller if foot is sliding
    
*   Different model avatar in animator should be that model&#39;s own avatar...instead of avatar definition that is used in animation rigging tab.
    

![image](https://github.com/Game-Developer-Community-Bangladesh/Project-Community---Boss-Battle/assets/12670678/c4688495-a77a-40b7-aedb-5422594e1912)

# Animation and Rigging

The same animation works on different rigs containing the same hierarchy and the same naming convention

*   Works on different scale, Same bone hierarchy / same bone structure with same naming convention
    
*   Same animation type (either humanoid or generic)
    
*   For all animation pivot should be in origin
    
*   Object transform should be reset/ zero out
    
*   Good practice: Making all animation from a single character/ rig
    
*   Maintain same export settings for all animations
    
*   Same body part on different characters should have same list of blend shapes maintaining same order ()