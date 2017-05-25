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

# Future Features

 * VR Mimic headset and controllers
 * Offset the VR Mimic position and orientation, allowing for easier testing
 * Add controller based arm orientation (for arm haptics)
 * Have the body mimic receive tracking data and blend the HMD heading for smooth tracking
 * Body mimic uses arm tracking data along with controller for arm, elbow and upper arm tracking
 * Bundle in the recording tool support to make gameplay & haptic testing easier.
 * Explosion support
 * Better recoil/explosion support in the PlayerBody's default 'GotHit()' style functions