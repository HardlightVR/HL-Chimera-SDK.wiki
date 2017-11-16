# Purpose

This page is for upgrading your NullSpace SDK (our old name) to the most recent Hardlight SDK (V0.9 or V1.0)

Upgrade: Delete your NullSpace SDK folder
Find and Replace 'using NullSpace.SDK' with 'using Hardlight.SDK'

## Assets

Before NullSpace v0.2, we used exclusively json .sequence/.pattern/.experience assets located in the StreamAssets/Haptics folder.

In between SDK versions v0.2 and v0.2.6 we used a ScriptableObject JsonAsset (.asset) located in the Resources folder. These stored internal HDF json. These were imported from Json.

Now runtime assets want to be in the native unity formats (HapticSequence, HapticPattern and HapticSequence)

These can be imported from Json files using Tools->Hardlight Window or created in the project window.

Check out the [Unity Assets page](Unity-assets) for more details

## Script Syntax
```C#
//Early - V0.2.0 Json Approach
HapticSequence seq = new HapticSequence();
seq.LoadFromAsset("JsonPath");
seq.CreateHandle(AreaFlags.All_Areas).Play();
```

```C#
//V0.2.1 - V0.2.6 JsonAsset Approach
HapticSequence seq = new HapticSequence();
seq.LoadFromAsset("JsonPath");
seq.CreateHandle(AreaFlags.All_Areas).Play();
```

```C#
//For code created haptics
//Create New Scrob Asset Usage
HapticSequence seq = HapticSequence.CreateNew(); //optional name parameter)
seq.LoadFromJson(Resources/"Haptics/sequence_name");
seq.CreateHandle(AreaFlags.All_Areas).Play();
```

```C#
//For existing created or imported
//Load Scrob Asset Usage
HapticSequence seq = seq.LoadFromJson("Haptics/sequence_name"); //Path: Resources/Haptics/sequence_name.asset
seq.CreateHandle(AreaFlags.All_Areas).Play();
```