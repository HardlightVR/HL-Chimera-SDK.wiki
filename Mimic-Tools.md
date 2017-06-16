The Mimic Tools are a collection of scripts related to easing the implementation time of upper body haptics for VR applications.

This tool is currently available in the Service 0.2.2 release.

# Mission Statement

Reduce the implementation cost of setting up precise upper body haptics.

# Features

 * Easily create dummy objects that copy the movement and orientation of the headset.
 * Easily create a body object that faces according to the HMD's heading.
 * Easily implement haptics onto the body based on the heading.
 * Have easily requested targets to aim shots at.
 * Easily hide the body from cameras (for Unity debugging)
 * Provide raycast checking for evaluating aim-able targets.

# Documentation

To Initialize the VRMimic tools, call the following
```C#
void Awake()
{
    VRMimic.Initialize();
    //Easy huh?
}
```

It is recommended to pass in the main camera and the layer of the Haptics Body Mimic (31).
This hides the Body Mimic object during the game view while leaving it visible in the editor for Debugging.
```C#
//This uses CameraExtension.HideLayer() to hide the PlayerBody from the game-view.
VRMimic.Initialize(Camera.main, 31);
//There is a minor 
```

## Getting the HardlightSuit

To use the HardlightSuit, you want a reference which you can get with the Find() method.
```C#
HardlightSuit suit = HardlightSuit.Find();
if (suit != null)
{
	//Some body functions like FindRandomLocation() and Hit()
	suit.Hit(body.transform.position + Random.onUnitSphere / 2, "pulse");
}
```

## Available Functions

*Documentation coming soon*

**HitNearest**(Vector3 point, HapticSequence/string, float maxDistance)  
Plays the sequence on the nearest HapticLocation within the maxDistance. Can take a filename in Resources/Haptics/[filename] or a HapticSequence.

**HitNearby**(Vector3 point, HapticSequence/string, float impactRadius)  
Plays the sequence on all HapticLocations within the impact radius of the point. Can take a filename in Resources/Haptics/[filename] or a HapticSequence.

**EmanatingHit**(AreaFlag origin, HapticSequence sequence, float impulseDuration = .75f, int depth = 2)  
Begins an emanating impulse at origin with the given haptic sequence, total impulse duration and depth of emanation.

**TraversingHit**(AreaFlag startLocation, AreaFlag endLocation, HapticSequence sequence, float impulseDuration = .75f) 
 
Traverses the sequence from the start location to the end location over a total impulse duration.

HitImpulse(Vector3 point, HapticSequence seq, float impulseDuration = .2f, int depth = 2, int repeats = 0, float delayBetweenRepeats = .15f, float maxDistance = 5.0f)  



 * Hit(Vector3 pos, HapticSequence seq)
 * HitImpulse(Vector3 pos)
 * HitImpulse(Vector3 pos, Effect eff)
 * HitExplosion() //Useful but does not tie into Desert of Danger's Explodables classes
 * RepeatedEmanations() //Should Rename RepeatedEmanations
 * DelayEmanation() //Should Rename DelayedImpulse
 * FindNearest(Vector3 source)
 * FindNearbyArea(Vector3 source)
 * 
 * 
 * 

# Future Features

 * VR Mimic headset and controllers
 * Offset the VR Mimic position and orientation, allowing for easier testing
 * Add controller based arm orientation (for arm haptics)
 * Have the body mimic receive tracking data and blend the HMD heading for smooth tracking
 * Body mimic uses arm tracking data along with controller for arm, elbow and upper arm tracking
 * Bundle in the recording tool support to make gameplay & haptic testing easier.
 * Explosion support
 * Better recoil/explosion support in the PlayerBody's default 'GotHit()' style functions