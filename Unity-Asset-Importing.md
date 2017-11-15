# This page is outdated.
**It referred to the temporary JsonAsset.cs ScriptableObject that has been replaced with [HapticSequence/HapticPattern/HapticExperience](Unity-Assets)**

In the recent V0.2.0 (Oh-2-Oh) of the service, there is a new asset importing step. This step involves converting a json asset into standalone HDF (Haptic Definition File). A HDF file can be played without any additional hierarchy structure.

## Importing Assets

Like Unreal, Unity has a native haptic asset format. These are created using the Package Importer tab in the Hardlight Window.

These instructions assume you have already imported the most recent Unity editor SDK.

### 0. Tutorial?

The Package Importer includes an embedded tutorial. You can press the green Start Tutorial button instead of reading these instructions if you want to get acquainted with the tool.

### 1. Open the Package Importer

Open Unity and select Tools->Hardlight Window. 
Dock the new window somewhere and then select the Package Importer tab.

### 2. Select the root package directory.

The package importer must have a source directory to import haptics from. This can be within or outside of your project. It might be in your downloads folder after [downloading Haptics.zip from us](https://drive.google.com/open?id=0BzDLhj68fxxvemJ2RTVWRnRTOU0).

*Note*: The current Unity SDK includes existing haptics within the StreamingAssets/Haptics folder. This is the default directory.

### 3. Create assets for desired content

If you have selected a populated haptic directory, the middle section of the Package Importer will display individual companies.
The format is as follows

**Company Name**
[Package Selector Dropdown]
Package description
[Button to Import all by Company Name]
[Button to Import this entire package]
[Import single sequence] [Import single pattern] [Import single experience]

I would recommend just importing all by NullSpace VR from the get-go.

**And now you're done!**

You can re-import individual files after tuning the source file, but **imported files always overwrite existing imported haptics**. They do not modify the source file's json however.

------

**[For Unreal Asset Importing](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Unreal-Asset-Importing)**
