In the recent V0.2.0 (Oh-2-Oh) of the service, there is a new asset importing step. This step involves converting a json asset into standalone HDF (Haptic Definition File). A HDF file can be played without any additional hierarchy structure.

## Importing Assets

### 1. Create HDFs of used files

To create HDFs, you must use the HapticAssetTools.exe. This is tedious so we have created a PowerShell script that scrubs a parent directory and creates HDFs for all found files. **The PowerShell script will be available soon.**

Unreal does [not yet support](https://answers.unrealengine.com/questions/486823/reimport-assets-from-command-line.html) doing nicer command line actions.

### 2. Import the HDFs to Unreal

After you have created the individual HDF files, they can be directly imported into Unreal Engine. You can achieve this by either dragging it directly into Unreal's Content Browser or by using the Import button on the browser.

**And now you're done!**

You can reimport assets if you change the source material. We're aiming to provide tools to make this easier.

------

**[For Unity Asset Importing](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Unity-Asset-Importing)**
