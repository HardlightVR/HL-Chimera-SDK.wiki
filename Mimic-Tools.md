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

# Demo

The demo scene for Mimic Tools is called Meteor Massage.

It creates projectiles and shoots them at the player (allowing the player to attempt to dodge them, or simply stand and feel body positional haptics)

**Minor Note**: The scene does **not** run out of the box. If it does not start, you must perform the following steps:

1. Add the [SteamVR Unity Plugin](https://www.assetstore.unity3d.com/en/#!/content/32647) to the project.
2. Replace the Camera Rig (or Missing Prefab) with a fresh [Camera Rig] prefab from the SteamVR plugin.
3. Assign the Mimic Test GameObject's Target Camera field with the Camera (eyes) from inside the newly added [Camera Rig]


# Documentation

![Sample Image](images/vr_mimic.png)  

To Initialize the VRMimic tools, call the following
```C#
public Camera targetCamera;
HardlightSuit suit;
void Awake()
{
    //This will set up the bulk of the VRMimic
    VRMimic.Initialize(targetCamera.gameObject);
    //Keeping a local ref to HardlightSuit makes later syntax nice and short.
    suit = HardlightSuit.Find();
}
```

It is recommended to pass in the main camera and the layer of the Haptics Body Mimic (default 31).
This hides the Body Mimic object during the game view while leaving it visible in the editor for Debugging.
```C#
//This uses CameraExtension.HideLayer() to hide the player's haptic body from the game-view.
VRMimic.Initialize(targetCamera.gameObject, 31);
```

## Getting the HardlightSuit

To use the HardlightSuit, you want a reference which you can get with the Find() method. Note, this function only calls FindObjectOfType<HardlightSuit> if it is null rather than a Unity GameObject.Find() which is far more expensive.
```C#
HardlightSuit suit = HardlightSuit.Find();
if (suit != null)
{
	//Some body functions like FindRandomLocation() and Hit()
	suit.Hit(body.transform.position + Random.onUnitSphere / 2, "pulse");
}
```

## Available Functions

**HitNearest** (Vector3 point, HapticSequence/string, float maxDistance)  
Plays the sequence on the nearest HapticLocation within the maxDistance. Can take a filename in Resources/Haptics/[filename] or a HapticSequence.

------
**HitNearby**( Vector3 point, HapticSequence/string, float impactRadius)  
Plays the sequence on all HapticLocations within the impact radius of the point. Can take a filename in Resources/Haptics/[filename] or a HapticSequence.

------
**EmanatingHit** (AreaFlag origin, HapticSequence sequence, float impulseDuration = .75f, int depth = 2)  
Begins an emanating impulse at origin with the given haptic sequence, total impulse duration and depth of emanation.

------
**TraversingHit** (AreaFlag startLocation, AreaFlag endLocation, HapticSequence sequence, float impulseDuration = .75f)  
Traverses the sequence from the start location to the end location over a total impulse duration.

------
**HitImpulse** (Vector3 point, HapticSequence sequence, float impulseDuration, int depth, int repeats, float delayBetweenRepeats, float maxDistance)  
Begins an emanation at the nearest flag from the provided point.
This function is special and is built to allow for repeating impulses. Use the repeats/delayBetweenRepeats parameters to control this.

------
**HitImpulse** (Vector3 point, Effect eff = Effect.Pulse, float effectDuration, float impulseDuration, float strength, int depth, float maxDistance)   
Begins an emanation (big surprise) that takes an Effect instead of a file. This function isn't really needed, but it aims to point out **you can create your own impulses & HapticSequence** without of these helper functions.

------
**FindNearestFlag** (Vector3 point, float maxDistance)  
Finds the nearest HapticLocation.Where on the HardlightSuit to the provided point

------
**FindAllFlagsWithinRange** (Vector3 point, float maxDistance, bool DisplayInEditor)  
This function finds all HapticLocations within maxDistance of the provided world space point.

------
**FindNearbyLocation** (Vector3 point, float maxDistance)  
Finds a Haptic Location near the source point.

------
**FindNearbyLocation** (Vector3 point, bool requireLineOfSight, LayerMask hitLayers, float maxDistance)  
Finds a Haptic Location near the source point. Requires line of sight and lets you specify which layers qualify as line of sight blockers.

------
**FindRandomLocation** (AreaFlag OnlyAreasWithinSet, bool DisplayInEditor)  
Returns a HapticLocation that is listed as one of the set. The bool is largely irrelevant but assists in debugging.

------
# Meteor Massage - Example Projectile

Within the distribution is a demo called Meteor Massage.

It features a script called Example Projectile. A simple collider marked as OnTrigger that allows for a diversity of easily called haptics on contact with a HardlightSuit trigger volume.

### Future Features (under consideration)

 * VR Mimic headset and controllers
 * Offset the VR Mimic position and orientation, allowing for easier testing
 * Add controller based arm orientation (for arm haptics)
 * Have the body mimic receive tracking data and blend the HMD heading for smooth tracking
 * Body mimic uses arm tracking data along with controller for arm, elbow and upper arm tracking
 * Bundle in the recording tool support to make gameplay & haptic testing easier.
