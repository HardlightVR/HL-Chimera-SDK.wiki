The Mimic Tools are a collection of scripts related to easing the implementation time of upper body haptics for VR applications.

This tool should be available soon (5/24/2017). It will be in the release after the Service 0.2.0 version.

# Mission Statement:

Reduce the implementation cost of setting up upper body haptics.

# Features

 * Easily create dummy objects that copy the movement and orientation of the headset and controllers.
 * Easily create a body object that faces according to the headset's heading
 * Easily implement haptics onto the body based on the heading
 * Have easily requested targets to aim shots at.
 * Easily hide the body from cameras (so it is still Unity debuggable.
 * Give good raycast checking for evaluating aim-able targets

# Documentation

To Initialize the Body Mimic tools, call the following
```
//To initialize the Body Mimic tools. Just call this function.
BodyMimic.Initialize();
```

It is recommended to pass in the main camera and the layer of the Haptics Body Mimic (31).
This hides the Body Mimic object during the game view while leaving it visible in the editor for Debugging.
```
//This uses CameraExtension.HideLayer() to hide the PlayerBody from the game-view.
BodyMimic.Initialize(Camera.main, 31);
```

## Getting the PlayerBody

If you need to use the functionality of the PlayerBody, you can use it's Find() method.
```
PlayerBody body = PlayerBody.Find();
if (body != null)
{
	//Some body functions like FindRandomLocation() and Hit()
	body.Hit(body.transform.position + Random.onUnitSphere / 2, "pulse");
}

```

## Available Functions

*Documentation coming soon*

 * Hit(AreaFlag where, HapticSequence seq)
 * EmanatingHit()
 * TraversingHit()
 * Hit(Vector3 pos, string file)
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