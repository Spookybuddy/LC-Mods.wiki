# Get the game into a Unity project
[Follow this tutorial to get the project setup](https://youtu.be/mZSg_R3UTak?si=boDhI-m2mSeVSHuU)

This tutorial is also useful to figure out how to create Asset Bundles, so please watch the whole thing.

# Bundle requirements
Create a folder for your Map Improvements. This folder will hold all assets used for the .bundle, and will be what is bundled up. The bundle should be named **MOON**improvements.bundle the **MOON** is the name of the SelectableLevel object, and capitalization does not matter. The **MOON** is used to determine which moon to apply the Improvements to. Then assign the file type to .bundle. This is a custom extension to simplify which bundles to look at.

### Prefabs
A map can have up to 3 different Improvements. These are Prefabs that will be spawned as a child of the *MapPropsContainer* object. To make sure the Improvements are positioned correctly, clone the *MapPropsContainer* object and move it outside of any parent object. Make sure you change the tag to Untagged afterwards too.

The only requirement for naming is that the Prefabs feature an **_** in the name. The Improvements can be named whatever you'd like, be it the name of the moon or a quick way of describing the Improvements. However, I recommend the names be MOON_A, MOON_B, MOON_C

### Instructions
The other requirement is the Improvement instructions. This is a .txt or Text Asset that allows for further edits to the moon beyond simply spawning in a Prefab. This **must** be formatted correctly, and any errors can prevent the improvements from working or even cause crashes. The formatting should be as follows:

`Object Name`  
`Tag`  
`EditEnum`  
`Additional information for certain EditEnums`  
` `  

The additional enter is required to separate the individual instructions.  

While the Config will default to Enabled, you can set the default setting for the Config by using an **@** in front of the one of the following:  
- Enabled
- Always
- Disabled
- Never
- Combine A
- Combine B
- Combine C
- Combine All
- Random A
- Random B
- Random C
- Random Any
- Random All  
Example:  
` @RandomAny `

Once you have listed out all of the instructions, or if you have no instructions, write out the description featured in the config for the object, placing a **#** in front to tell the program to stop.

` #Here's what the description would look like. This is useful for describing the Improvements beyond the name of the object. `

### EditEnum Options
- **Enable**  
    - Enables the object  
` Object Name `  
` Tag `  
` Enable `  
` `  
- **Disable**  
    - Disables the object  
` Object Name `  
` Tag `  
` Disable `  
` `  
- **Destroy**  
    - Destroys the object  
` Object Name `  
`Tag `  
`Destroy`   
` `  
- **Move**  
    - Moves the object. Static objects cannot be moved.  
`Object Name`  
`Tag`  
`Move`  
`x, y, z`  *The position the object will move to, relative to its parent*  
` `  
- **Rotate**  
    - Rotates the object. Static objects cannot be rotated  
`Object Name`  
`Tag`  
`Rotate`   
`x, y, z`  *The rotation the object will be set to, relative to its parent*  
` `  
- **Scale**  
    - Scales the object. Static objects cannot be scaled  
`Object Name`  
`Tag`  
`Scale`   
`x, y, z`  *The scale the object will be set to, relative to its parent*  
` `  
- **All Transforms**  
    - Combines Move, Rotate, and Scale to apply to the object. Scale is optional. Static objects cannot be transformed  
`Object Name`  
`Tag `  
`AllTransforms`   
`x, y, z`  *The position the object will move to, relative to its parent*  
`x, y, z`  *The rotation the object will be set to, relative to its parent*  
`x, y, z`  *The scale the object will be set to, relative to its parent. OPTIONAL*  
` `  
- **Clone**  
    - Creates a clone of the object. This clone will be given the listed transforms. Static objects cannot be cloned  
`Object Name`  
`Tag`  
`Clone`   
`x, y, z`  *The position the object will move to, relative to its parent*  
`x, y, z`  *The rotation the object will be set to, relative to its parent. OPTIONAL*  
`x, y, z`  *The scale the object will be set to, relative to its parent. OPTIONAL*  
` `  
- **Water**
    - Can be used to apply the base game water material and/or the drown script to the object. Requires a MeshRenderer to get the material. Requires a Rigidbody to get the drown script. Both are optional.  
`Object Name`  
`Tag`  
`Water`    
` `  
- **Reverb**
    - Add the AudioReverbTrigger script to an object and assigns the Reverb Preset with the given index:  
`Object Name`  
`Tag`  
`Reverb`  
`i`  *The index of the desired Reverb Preset*  
`True` *Mark as interior lighting, used for LethalElements. OPTIONAL*  
` `  
- **Has Trees**
    - Adds the TerrainObstacleTrigger script to all objects matching the name and tag and with colliders marked as trigger. Use when you add in trees or other obstacles you want destroyed when hit with the Cruiser.  
`Trigger Name`    
`Tag`    
`HasTrees`    
` `    
- **Hazards**  
    - Point where hazards (Landmines, Turrets, Spiketraps, etc) could potentially spawn.  
`Object Name`  
`Tag`  
`Hazards`  
`Radius` *The radius in which the hazard could spawn*   
` `  
- **Kill Trigger**  
    - Area that kills players upon entry. Requires Collider with isTrigger set to true.  
`Object Name`  
`Tag`  
`KillTrigger`  
` `  
- **FireExit**  
    - Clone a fire exit and set the exit number. This should be applied to the InteractTrigger of the fire exit with the script.    
`Object Name`  
`Tag`  
`FireExit`   
`x, y, z`  *The position the object will move to, relative to its parent*  
`x, y, z`  *The rotation the object will be set to, relative to its parent*  
`x, y, z`  *The scale the object will be set to, relative to its parent*  
`ID`  *The EntranceID for the exit. Should be the next number after the last fire exit. So if there were 2 other fire exits on the map, this should be 3*  
` `  

# Bundling
Once there is both a Prefab and a Text Asset with the same name, the asset bundle can be bundled up and the **MOON**improvements.bundle can placed in the same location as MapImprovements.dll. Custom moons do not need to be in the same area, as the Improvements compare names when landing on a moon. Please test to see if your Improvements are working. The Bepin.Log can be useful to find any errors, see if your bundle and instructions were loaded, and see if the edits are applied when landing.