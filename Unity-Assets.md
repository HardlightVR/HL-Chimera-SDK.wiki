In the Hardlight SDK, Unity has a native haptic asset format. These assets derive from the Unity ScriptableObject class.

These can be created in editor or imported from JSON using the Package Importer tab in the Hardlight Window.

# Creating Assets in Editor

You can create and edit Unity haptic assets in the editor.  

![Creating assets in the editor](images/asset_creation.png)  

In the project window, right-click in the Project window and select Create->Hardlight->(Sequence, Pattern or Experience)
This creates an asset in the selected directory.

It is recommended to assign the tags 'Haptics' and 'Sequence/Pattern/Experience' depending on the file.

![Creating assets in the editor](images/custom_inspector.png)  
Each of the three asset types has a custom inspector.  
You can add or remove elements. You can adjust parameters like time, duration, strength, which effect, sequence or pattern used.  
Finally, the preview button will play effects right out of the editor.

Due to each asset having the '.asset' extension, they also have a custom icons to ease developer workflow:

HapticSequence - single green star.
HapticPattern - three blue stars.
HapticExperience - yellow galaxy.

## Importing From JSON

![Creating assets in the editor](images/importing_assets.png)  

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

You can re-import individual files after tuning the source file, but **imported files will reimport required components**. They do not modify the source file's json or the already existing ScriptableObject assets.

# Important Importing Notes

* When importing assets, it will create needed references - importing a pattern will also import the sequences it references.  
* When importing many assets, it will re-use commonly referenced elements. If two patterns use the same sequence in JSON, they will both point to the same created HapticSequence.
* On each new import it will not use references among already imported elements. If you import all sequences, and then import all patterns, you will end up with many duplicate sequences. **This will be fixed later**


------

**[For Unreal Asset Importing](Unreal-Asset-Importing)**
