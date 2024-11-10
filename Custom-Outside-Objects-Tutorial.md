# Get the game into a Unity project
[Follow this tutorial to get the project setup](https://youtu.be/mZSg_R3UTak?si=boDhI-m2mSeVSHuU)

This tutorial is also useful to figure out how to create Asset Bundles, so please watch the whole thing.

# Bundle requirements
Create a folder for your Custom Outside Objects. This folder will hold all assets for the .coo, and will be what is bundled up. Assign the bundle name to whatever you'd like. Then assign the file type to .coo. This is a custom extension to simplify which bundles to look at.

The mod looks for all SpawnableOutsideObjectDef from LethalLib. This can be created by selecting ***Create > ScriptableObjects > SpawnableOutsideObject***. Once created, two things are required:
- [**The Object**](https://github.com/Spookybuddy/LC-Mods/wiki/Custom-Outside-Objects-Tutorial/_edit#the-object)
    - This can be made by copying one of the base game objects found at ***Assets>LethalCompany>Game>ScriptableObjects>SpawnableOutsideObject***
- **The rarity**
    - This is the animation curve. The X is a random value from 0-1, and the Y is the amount spawned. Take a look at the vanilla moons and their rarities to get an idea of how it should be.

### The Object
This is where the settings for the object are assigned.
Requirements:
- [**The Prefab**](https://github.com/Spookybuddy/LC-Mods/wiki/Custom-Outside-Objects-Tutorial/_edit#the-prefab)
    - The GameObject that spawns
- **Spawn Facing Away From Wall**
    - Does as the name suggests
- **Object Width**
    - The distance from the edges of the NavMesh the object can spawn. Larger for larger Prefabs
- **Spawnable Floor Tags**
    - The tags that are valid for the Prefab to spawn on. Ensure they are spelt correctly.
- **Rotation Offset**
    - The rotation applied to the Prefab. If your object has been rotated, set those axes here.

### The Prefab
This the Object itself. The object will be spawned slightly below ground level. Please not that the terrain is often very uneven, and your object should extend down a bit further than you anticipate to account for this.

### Bundling
Once you have a folder containing the above requirements, double check the AssetBundler Configure settings to ensure the .coo is not dependent on any other folders. Then build out the Asset Bundles, take your .coo bundle and place it in the same location as the CustomOutsideObjects.dll. Now your objects should be added and able to spawn on the moons that have matching tags. The Bepin.log should tell you which objects are read in, and will provide errors if something is missing or wrong.