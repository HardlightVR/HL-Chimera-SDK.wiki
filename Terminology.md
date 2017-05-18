#### Area
An area on the suit refers to a set of physical feedback zones. Although there are 16 physical zones, there are more than 16 areas: for example, `Back_Both` refers to the two back zones, and `Left_All` refers to all zones on the left side of the body. Areas can be combined using bitwise operations, such as `Left_All | Right_All`, or `Chest_Left | Forearm_Left`.  

For more information on these processes, look at the [Area Flags](Area-Flags) page.

![A picture of the 16 haptic feedback zones on the suit](images/suit.png)

#### Effect
An effect is the smallest haptic building block that is available to you. A list of effects is available at [here](haptic-effects). Each effect can be modified with a strength level from `0.0` (weakest) to `1.0` (strongest). 

#### Sequence
A haptic sequence is a list of one or more effects. A sequence file is not location specific; it only cares about a collection of effects, their associated durations, and their time offsets. For instance, to define a "taptaptap" sequence, one might string together three click effects at one second intervals. Later, this sequence can be played on on any area and can be referred to by name in pattern files. 

#### Pattern
A haptic pattern is a list of one or more sequences, each bound to a specific area. Defined patterns can be further composed into full experiences, or played alone. Additionally, individual sequences can be time-offset to occur before, after or alongside other haptics.

#### Experience 
An experience is a collection of patterns with time offsets. Experience files are useful when you want to create a long, on-rails experience, or a short one composed of multiple patterns. Again, each pattern can be time-offset allowing for specific control.

#### Impulse
An impulse is a broad term to describe multi-pad haptics that are created at runtime, usually through forms of graph traversal. Impulses allow for customization of which effect is traveling or moving. Controlling the duration of the entire impulse or for each step along the way is easily achievable. Attenuation, or change in effect strength over the course of the impulse is mostly implemented.

There are several types of Impulse

* Traversal - Point A to Point B
* Emanation - Starting at Point A, expanding to all unvisited neighbors with each step.
* Gathering - Starting at many points, gathering at a single destination point
* Pressure - Point A, expanding to more locations but maintaining the effect on origin point.

Gathering and Pressure are not yet implemented. For more information, [view the C# Impulse Generator page](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Impulse-Generator). Unreal Impulses are scheduled for support after the service v0-2-0 release.