# What Tracking Means

Tracking (on this page) refers to the aspect of tracking the user's body, arms and general movement then making that data available and easily usable for developers.

There are two primary goals for tracking: Precision Haptics & Body Representation

Purposes that are not primary goals for our tracking: Full Body Motion Capture, Tracked Action as Input (like waving your arm and having that behave like an gesture/input action)

## Hardware

The suit uses 3 IMUs. One is located in the center chest LED pad and two are located in the upper arm pads (left and right). They are 9-axis IMUs. This means 3-axis gyroscope, 3-axis accelerometer and 3-axis magnetometer.

The IMUs provide their orientation in the form of a constant stream of orientation quaternions. We intend to expose other configuration options of the IMU, but which of the myriad of options hasn't been decided quite yet.

## Released

We have currently released the [Body Mimic tools](Mimic-Tools), a simplistic tool-set that creates a torso mimic based on the HMD's position, orientation and movement.

### Precision Haptics

The Body Mimic tools serve the general purpose for easily achieving Precision Torso Haptics (when the haptics feel very believable with the location of the player's body.

### Body Representation

The current body mimic tools automatically hide the body analog from the player. This is because the body analog's motion is delayed and exaggerated at points. It does not as much 'track' the user as it 'assumes' where the user will be.

## Unreleased

**The current released SDK might likely have tracking entirely disabled.**

We have improvements to the body mimic tools that have not yet been rolled out. One major improvement is the addition of haptic arms. Arms can be added with simple commands. It creates an arm object from a prefab and then attaches it to the body mimic. 
The arms will be capable of using either the upper-arm IMU or a Vive Tracker attached to the upper arm pad.

### Precision Haptics

As part of their creation, arms will show up in haptic-related searches for locations (such as a GetNearestArea, FindNearbyLocation, etc) to allow for precision arm haptics.

### Body Representation

One area of consideration is how best to allow for developers to easily implement animated avatars.