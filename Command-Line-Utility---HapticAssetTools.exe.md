Provided in the newest version of the service is a command line utility known as the HapticAssetTools

The purpose of this utility is to parse and translate haptic json files into HDFs (Haptic Definition File) which serve as the standalone assets that are used to create the engine dependent assets ([Unity](Unity-Assets) or [Unreal](Unreal-Asset-Importing)).

The utility is called from inside of the Unity and Unreal editors directly. It can also be executed from the Command Line. It is installed where you choose to install the Hardlight Service. It can be found in the Windows registry (HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Hardlight VR\AssetTool)

## Allowed Options

[**--help**]: Displays the available options  
[**--root-path arg**]: Set the root haptics directory (in the event some patterns or experiences use elements from a different haptic package)  
[**--list-packages**]: Shows the found packages  
[**--json**]: You MUST pass this command to get actual HDF content (and then take the string output and save it to a file). This is a relic from when you would choose between a json and a flatbuffer output.)  
[**--generate-asset arg**] Specify the effect to generate binary asset.  
[**--out-file arg**] Used to control where the binary asset will go.  

You should not need to use the HapticAssetTools, but if you need to develop a specialized build pipeline, this page exists to help you. If you need further assistance related to this, feel free to contact us!