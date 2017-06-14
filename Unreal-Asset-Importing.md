# Brief Note

In the recent V0.2.0 (Oh-2-Oh) of the service, there is a new asset importing step. This step involves converting a json asset into standalone HDF (Haptic Definition File). A HDF file can be played without any additional hierarchy structure.


# Table of Contents

* [Importing Assets](#importing-assets)  
* [Creating HDFs](#1-create-hdfs-of-used-files)  
* [Import the HDFs into Unreal](#2-import-the-hdfs-into-unreal)  
* [Alternative to Importing: Authoring Haptics in UE4](#alternative-authoring-ue4-haptics-in-engine)  

## Importing Assets

### 1. Create HDFs of used files

To create HDFs, use the testbench application [**Haptics Explorer**](https://drive.google.com/open?id=0BzDLhj68fxxvM1VNcmhRejhkN1k). This application serves as a place for creating and testing new haptic effects. 

To create HDFs for an entire Package, look at the top left quadrant and press the cardboard box button. It should prompt you to open the new directory (the error reporting is a bit subpar right now). 

If it doesn't provide the easy-open button, the new HDFs are located in:

**<Haptics Explorer Location>HapticsExplorer_v_#_#_Data/StreamingAssets/Haptics/<SelectedPackage - Converted>**

You can drag these right into Unreal to import them.

External conversion is currently required because Unreal does [not yet support](https://answers.unrealengine.com/questions/486823/reimport-assets-from-command-line.html) doing JSON-to-HDF command line operations.

An additional option outside of Haptics Explorer is the [HapticAssetTools.exe](Command-Line-Utility---HapticAssetTools.exe)

### 2. Import the HDFs into Unreal

After you have created a directory of HDFs, or individual HDF files, they can be directly imported into Unreal Engine. You can achieve this by either dragging it directly into Unreal's Content Browser or by using the Import button on the browser.

**And now you're done!**

You can reimport assets if you change the source material. We're aiming to provide tools to make this easier.


### Alternative: Authoring UE4 Haptics in Engine

You can create assets in Engine.

**Step 1**: Click Add New in the Content Browser.  

**Step 2**: Miscellaneous->Haptic ([Sequence, Pattern or Experience](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Terminology))  

**Step 3**: Name the new Asset  

**Step 4**: Double click the new asset and edit it.  

All asset types use an array of elements combined with Time-Offsets (like [Element 2] should play 1.3 seconds after this Haptic starts).  

 * Sequences use an array of [Effects](haptic-effects) paired with duration and strength.  
 * Patterns use an array of Sequences paired with [Location](Area-Flags) information.  
 * Experiences use an array of Patterns.  

**Step 5**: Populate with Array elements to your fancy.

* Patterns and Experiences will reference other existing assets in your project (and play their array of elements when their own time-offset is reached.)

**Step 6**: Test your Haptic (Create a Handle and tell the Handle to Play)

**Step 7**: Iterate and Improve - Haptics are a relatively unexplored field, so try a couple different ways of creating the same thing. 

Engine-authored assets do not yet support exporting (to non-UE4 version of assets) or a fancy editing interface (coming - eventually)

------

**[For Unity Asset Importing](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Unity-Asset-Importing)**
