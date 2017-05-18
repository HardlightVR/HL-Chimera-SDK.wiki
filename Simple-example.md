If you prefer text, go [here](#text-guide).

First, drag the `NSManager` prefab into the scene.
![Drag the NSManager prefab into the scene](images/nsmanager_prefab.PNG)*This image is slightly out of date*

Second, create a new script for your haptics code, or integrate into an existing one.
![Create a new script, or use an existing one](images/new_script.png)

Third, write some code to trigger the haptics.

```c#
using UnityEngine;
using NullSpace.SDK;

public class Haptics : MonoBehaviour 
{
    HapticSequence pulse;

    void Start () 
    {
        pulse = new HapticSequence();

        //This is where we load the native Unity asset that we imported.
        pulse.LoadFromAsset("Haptics/pulse");
    }

    void OnGUI()
    {
        if (GUI.Button(new Rect(200, 100, 200, 100), "Feel stuff"))
        {
            //This creates a new handle, plays the handle and then disposes of the handle
            pulse.Play(AreaFlag.All_Areas);
        }
    }
}
```

![Click play and see if it worked](images/play.PNG)

For more, move on to [file-defined haptics](file-defined-haptics).


### Text guide
1. Drag the `NSManager` prefab into the scene. 
2. Create a new script, or use an existing one.
3. Bring the SDK into scope:
    ```c#
    using NullSpace.SDK;
    ```

4. Place something like the following into the `OnGUI()` function:
   ```c#
   if (GUI.Button(new Rect(20, 80, 120, 40), "Touch World!")) 
   {  
        HapticSequence seq = new HapticSequence();  
        seq.LoadFromAsset("Haptics/pulse");  
        seq.Play(AreaFlag.All_Areas);  
   }
   ```
This will immediately trigger a brief pulse on all of the pads.

#### Further reading
- To move on to file-defined haptics, look [here](file-defined-haptics).