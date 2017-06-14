In the recent V0.2.0 (Oh-2-Oh) of the service, there is a new asset importing step. This step involves converting a json asset into standalone HDF (Haptic Definition File). A HDF file can be played without any additional hierarchy structure.

## Importing Assets

### 1. Create HDFs of used files

To create HDFs, use the testbench application [**Haptics Explorer**](https://drive.google.com/open?id=0BzDLhj68fxxvM1VNcmhRejhkN1k). This application serves as a place for creating and testing new haptic effects. 

To create HDFs for an entire Package, look at the top left quadrant and press the cardboard box button. It should prompt you to open the new directory. If it doesn't, they are located in

<Haptics Explorer Location>HapticsExplorer_v_#_#_Data/StreamingAssets/Haptics/<SelectedPackage - Converted>

You can drag these right into Unreal to import them.

External conversion is currently required because Unreal does [not yet support](https://answers.unrealengine.com/questions/486823/reimport-assets-from-command-line.html) doing JSON-to-HDF command line operations.

An additional option outside of Haptics Explorer is the [HapticAssetTools.exe](Command-Line-Utility---HapticAssetTools.exe)

### 2. Import the HDFs to Unreal

After you have created a directory of HDFs, or individual HDF files, they can be directly imported into Unreal Engine. You can achieve this by either dragging it directly into Unreal's Content Browser or by using the Import button on the browser.

**And now you're done!**

You can reimport assets if you change the source material. We're aiming to provide tools to make this easier.

------

**[For Unity Asset Importing](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Unity-Asset-Importing)**
