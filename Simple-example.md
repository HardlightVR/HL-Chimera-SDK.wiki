If you prefer text, go [here](#text-guide).

First, drag the `NSManager` prefab into the scene.
![Drag the NSManager prefab into the scene](images/nsmanager_prefab.PNG)

Second, create a new script for the haptics code, or integrate into an existing one.
![Create a new script, or use an existing one](images/new_script.png)

Third, write some code to trigger the haptics.

```c#
using UnityEngine;
using System.Collections.Generic;

//for NSManager and DataModel
using NullSpace.SDK;
//for HapticEffect, HapticFrame, HapticSample, etc.
using NullSpace.SDK.Haptics;
//for using the raw Effect and Location enums
using NullSpace.API.Enums;

public class HapticsYay : MonoBehaviour {

    private DataModel haptics;

    void Start () {
        
        this.haptics = NSManager.Instance.DataModel;
	}
	
	void Update () {
	
	}

    void OnGUI()
    {
        if (GUI.Button(new Rect(200, 100, 200, 100), "Feel stuff"))
        {
            var effects = new List<HapticEffect>() {
                new HapticEffect(Effect.Smooth_Hum_50, Location.Chest_Left, 5.0f, 0.0f, 10)
            };
            this.haptics.Play(effects);
        }
    }
}
```

For context, `DataModel` is the engine that allows haptic effects to be layered on top of each other, have durations, and have time delays. This layering effect is priority: effects with higher priorities play over effects with lower priorities. See more [here](priorities). 

And finally, test out the scene. Hit play, and make sure that the suit connected (you'll see a message *Suit connected*)
![Click play and see if it worked](images/play.PNG)

Now you can move on to bigger and better things. Check out [code-defined haptics](code-defined-haptics) or move on to [file-defined haptics](file-defined-haptics).


### Text guide
1. Drag the `NSManager` prefab into the scene. 
2. Create a new script, or use an existing one.
3. Bring the SDK or parts of the API into scope:
    ```c#
    using NullSpace.SDK; //for NSManager and DataModel
    using NullSpace.SDK.Haptics; //for HapticEffect, HapticFrame, HapticSample..
    using NullSpace.API.Enums; //for Location and Effect
    ```

4. Place something like the following into the `OnGUI()` function:
   ```c#
   if (GUI.Button(new Rect(20, 80, 120, 40), "Touch World!")) {
        NSManager.Instance.DataModel.Play(new List<HapticEffect>() {
            new HapticEffect(Effect.Smooth_Hum_50, Location.Chest_Left, 5.0f, 0.0f, 10)
        });
    }
   ```
This will immediately trigger a smooth hum for 5 seconds.

Breaking it down:
```c#
    new HapticEffect(Effect.Smooth_Hum_50, Location.Chest_Left,   5.0f,     0.0f,  10)
    //     waveform ------^      location -----^     duration ----^   delay -^     ^-- priority
```  

***
#### Further reading
- To make more complex code-defined haptics, go [here](code-defined-haptics) 
- To move on to file-defined haptics, look [here](file-defined-haptics).