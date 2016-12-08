Note: **all haptics must be within one folder**. 

*The directory structure of haptic files is under development. We do not want to rush this, as it will impact backwards compatibility and will shape the future SDK.*

***


For examples of file-defined haptics, see the `StreamingAssets/NS Haptics` directory in the SDK. 
Haptic files come in three flavors: [sequences](#sequences), [patterns](#patterns), and [experiences](#experiences).



### Sequences
A sequence is a list of *one or more [waveforms](haptic-effects)* that play on a single motor. 
Sequence may map directly onto a single waveform, but this is not necessary.

```json
    {"sequence":
      [
        {
          "time" : 0.0,
          "atom" : {"waveform" : "Sharp_Tick_100"}
        },
        {
          "time" : 0.2,
          "atom" : {"waveform" : "Sharp_Tick_100"}
        },
        {
          "time" : 0.4,
          "atom" : {"waveform" : "Sharp_Tick_100", "duration" : 1.0}
        }
      ] 
    }
```

This sequence contains three waveforms, each at different time offsets. The list of possible waveforms is in the API Docs under `NullSpace.API.Enums.Effects`.

### Patterns
One step up from sequences, patterns are the bread and butter of a haptic artist. A pattern is a collection of sequences on at different locations.
Think a gunshot, a punch, a teleportation effect, or a shockwave. 

```json
       {  
         "pattern":[  
            {  
               "time":0.0,
               "frame":[  
                  {  
                     "sequence" : "rumble.sequence",
                     "location" : "lower_ab",
                     "side" : "inherit",
                     "repeat" : 2
                  }
               ]
            }
         ]
      }
```

This is a pattern containing only one time offset. A `frame` is a slice into time, which can contain multiple sequences on multiple motors. 

Here, the sole offset's frame contains only one sequence. Specification of where that sequence should play is left up to an experience file, or the programmer at runtime. This is indicated by `"side" : "inherit"`. 

**The location of sequences must be specified here.**


### Experiences
An experience is best thought of as a collection of time indexed patterns, and is suitable for long running (think movie-like, on-rails) haptic experiences. 

```json
    {  
       "experience": [  
        {  
             "time": 0.0,
             "pattern" : "lower_pads_rumble.pattern",
             "side" : "mirror",
             "repeat" : 5
        }
       ]
    }
```
This is a basic experience containing only one pattern. This pattern is referenced by name, and is repeated five times. Additionally, this pattern will run on both sides of the suit (`"mirror"`) if `lower_pads_rumble` is using the `"inherit"` modifier. If `lower_pads_rumble` specifies a side, then it **will not be overridden**. Patterns are simple array elements in an experience. 

***

### Use in Unity
After you save your file with the correct extensions (`.pattern`, `.pat`, `.experience`, `.exp`, `.sequence`, `.seq`), it can be used through the SDK.

**Be sure to validate the files first, as explained [here](haptics-validator)**. 

First, acquire a reference to `NSManager.Instance.HapticLoader`. Also, set the `BasePath` property, which specifies where to 
find the haptic files.

```c#
    var haptics = NSManager.Instance.HapticLoader;
    haptics.BasePath = System.IO.Path.Combine(Application.streamingAssetsPath, "Your Haptics Folder");
```

Then, play an experience, pattern or sequence using the relevant methods.

```c#  
    haptics.PlayPattern("lava_burn", Side.Left);
    haptics.PlayPattern("lava_burn"); //will default to Side.Mirror if not specified
    haptics.PlayExperience("lava_2016_the_movie")
    haptics.PlaySequence("ouch_sharp", Location.Chest_Left)
```

These methods are designed for ease of use, but come with some caveats. 

__Be aware that the first time a file is played, it will be hot loaded into memory.__ 

If you attempt to play a gigantic experience file, it may take a while to load. While this 
operation is asynchronous, there *will* be a delay present between programmatic triggering and feeling it on the suit. 

To solve this, explicitly load large files up front in a Start() method. You may choose to block while waiting for the file like so:
```c#
    haptics.LoadBlocking("whatever.pattern"); //note the file extension, to help the SDK find the file 
```

Or load asynchronously:
```c#
    var result = haptics.LoadAsync("whatever.exp", OptionalAsyncCallback); //note the extension, and optional callback
```
Here, `result` will be an `IAsyncResult` which can be queried to see if the load is complete.
To play a previously loaded file, use the same methods as above.
