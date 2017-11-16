# Hardlight Quickstart

Current requirements:
- Windows (7, 8, 8.1, 10)

### Install and enable the runtime
1. See the [README.md](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/blob/master/README.md) in this repo

###  Verify that the hardware is working 
1. Plug the suit into its power source. The motors should play a startup routine; you should count 16 activations.
2. Plug one end of the Micro USB into the suit, and the other end into a free USB port on your computer.

### Unity SDK
The minimum required version of Unity varies.  
If you want to use the Haptic Explorer, we recommend **Unity 5.3.4f1 or later**.  
We have tested the core functionality of our plugins as early as the introduction of Unity 5. Prior versions of Unity require a Unity 4 Pro license to run native plugins. Send devs@nullspacevr.com an email if you're concerned about Unity compatibility.

#### Run the test scene
1. Import the Hardlight SDK into Unity (*Assets → Import Package → Custom Package*), or
double click the `.unitypackage` provided in this repo
2. Open the scene `Hardlight SDK/Demos/Haptics Explorer/Haptics Explorer.unity` in the Unity Editor
3. Hit play. You should see a collection of elements on the right. Green elements will play on the entire suit. The lower left column provides different modes for applying haptics on the suit.

***

#### Further reading
- Try out other features of the [Haptics Explorer](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Haptics-Explorer) test bench, as well as it's many included haptic effects.
- Simple Unity [haptics](simple-Unity-example)!
- Having setup problems? Check the [Setup Troubleshooting](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Setup-Troubleshooting) page.