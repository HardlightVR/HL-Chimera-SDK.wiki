This page digs into Unity & Unity editor specific problems or errors you might encounter. 
If you encounter something not on this list, go ahead and [contact us](contact-us).

**Table of Contents**

* [Imported UnityPackage causes Exceptions](#systeminvalidoperationexception)  
* [Imported asset behaves like missing script reference](#imported-haptic-assets-are-missing-script-reference)
* [Hardlight Window Refreshes on Play/Pause](#the-hardlight-editor-window-refreshes-every-time-i-pauseplaystop-a-scene)

## System.InvalidOperationException

Right after you import the unitypackage a pair of errors appear that read

```
System.InvalidOperationException: Operation is not valid due to the state of the object
  at Mono.Cecil.ModuleDefinition.ProcessDebugHeader () [0x00000] in <filename unknown>:0 
  at Mono.Cecil.ModuleDefinition.ReadSymbols (ISymbolReader reader) [0x00000] in <filename unknown>:0 

Blah, blah, blah, I'm your compiler and I don't like eating my broccoli.
```

These errors are useless garbage that **can be completely ignored**. Anyways, you're probably a programmer, you should be used to seeing errors. It builds character.

## Imported Haptic Assets are 'Missing Script Reference'

This is a minor situational bug we have encountered. An asset won't play any haptics when used. It should alert you to a problem with the asset from within the NSLoaderWrapper.dll with the problematic path. When you select the scriptable object, it might say 'Missing Script Reference' in the inspector. You can solve this by reimporting the asset (if there weren't any changes). 

We attempted to solve this by re-selecting the intended script 'JsonAsset' from within the NSLoaderWrapper.dll. My dev environment files used the DLL in the x86 folder (there is also one in the x86_64 folder). On one occasion this did not fix this issue. I think this was the result of some merging problem with meta files. Will update if it pops up again.

## The Hardlight editor window refreshes every time I pause/play/stop a scene

This is a temporary inconvenience. I am going to set better serialization than what Unity allows out of the box. However that will have to wait for the next release.


