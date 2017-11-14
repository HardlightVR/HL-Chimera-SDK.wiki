In the Hardlight SDK, Unity has a native haptic asset format. 

These can be created in editor or imported from JSON using the Package Importer tab in the Hardlight Window.

# Creating Assets in Editor

You can create and edit Unity haptic assets in the editor.  
In the project window, right-click in the Project window and select Create->Hardlight->(Sequence, Pattern or Experience)

This creates an asset in the selected directory. You can then add elements and modify parameters in the Inspector.

This interface provides support for a preview button which will play 

HapticSequence has a single green star icon. HapticPattern has a icon of three blue stars. HapticExperience's icon is a yellow galaxy. The purpose of these icons is to easily distinguish between the asset type.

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

I would recommend just importing all by Hardlight VR from the get-go.

**And now you're done!**

You can re-import individual files after tuning the source file, but **imported files always overwrite existing imported haptics**. They do not modify the source file's json however.

------

**[For Unreal Asset Importing](Unreal-Asset-Importing)**
