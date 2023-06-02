## Concern

Today we add other mods manually to mod zips which is time-consuming and makes it hard to track changes

## Solution

https://wiki.vintagestory.at/index.php/Modding:CompatibilityLib

it seems like the folder structure way has:

*Pros*
-  is more versatile (can patch a patch in another mod) and add assets that depend on mods
-  its clear from the file structure which recipes/patches are dependent on which mods.
*Cons*
- recipe for same item can be spread across multiple files (mod dependent one will be loaded when mod is there - but in wandered isles we require all the same mods for everyone, so dont think this is a real con for us)
- doesnt look like you can make a recipe depend on 2 mods at the same time just through structure

The dependson way seems like it has:

*Pros*
-  it allows you to create a single file for an item meaning you don't have additional file structure. 
- you can depend on 2 mods at the same time using multiple mods in dependson
*Cons*
- its less clear from the file structure which recipes/patches are dependent on which mods possibly making it harder to develop
- using /enabled + dependson over and over in recipes to enable them instead of just placing them in a path feels more complex

I personally like the folder structure way and think its probably cleaner. But I can see how dependson might be absolutely required in cases where we want to depend on multiple mods. But in that case, maybe we can 
1. choose a base mod to depend on first
2. place the patch/asset in that base mod's compatibility folder
3. add the dependson for multiple other mods inside the patch which is in the compatibility folder