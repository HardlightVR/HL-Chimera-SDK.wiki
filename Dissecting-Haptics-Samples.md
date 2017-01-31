This page is for taking apart several provided samples as well as talking about the thoughts behind their creation.

## Experience: MECH STOMP

Mech Stomp is made up of many Left-Right-Repeat individual stomps at decreasing intervals.

**Mech_stomp.experience component**

		{"time" : 0.0, "pattern" : "ns.demos.mech_stomp_left"},  
		{"time" : 1.2, "pattern" : "ns.demos.mech_stomp_right"},  
		*[Repeated stomps at decreasing intervals]*

It is then followed by an intense segment and a light haptic effect.

**Mech_stomp.experience ending component**

		{"time" : 11.2, "pattern" : "ns.demos.intense"},  
		{"time" : 13.0, "pattern" : "ns.demos.on_fire"},  
		{"time" : 15.0, "pattern" : "ns.demos.on_fire"}  

Let's look at one of the stomps (Left and Right only differ in their area flags)

**Mech_stomp_left.pattern**

		{"time" : 0.00, "sequence" : "ns.demos.HeavyBuzz", "area": "Lower_Ab_Left"},  
		{"time" : 0.05, "sequence" : "ns.demos.HeavyBuzz", "area": "Mid_Ab_Left"},  
		{"time" : 0.1, "sequence"  : "ns.demos.HeavyBuzz", "area": "Upper_Ab_Left"},  
		{"time" : 0.15, "sequence" : "ns.demos.HeavyBuzz", "area": "Chest_Left"},  
		{"time" : 0.2, "sequence"  : "ns.demos.HeavyBuzz", "area": "Shoulder_Left"},  
		{"time" : 0.2, "sequence"  : "ns.demos.HeavyBuzz", "area": "Shoulder_Left"},  
		{"time" : 0.3, "sequence"  : "ns.sharp_tick",      "area": "Shoulder_Left"},  
		{"time" : 0.4, "sequence"  : "ns.sharp_tick",      "area": "Upper_Arm_Left"},  
		{"time" : 0.5, "sequence"  : "ns.sharp_tick",      "area": "Back_Left"},  
		{"time" : 0.5, "sequence"  : "ns.demos.HeavyBuzz", "area": "Back_Left|Upper_Arm_Left|Chest_Left"}  

The general idea here is that it begins in the lower sections and moves up the body. Due to the greater delays the farther the feet, the more it feels like a movement going up the user's body. Due to the use of ns.sharp_tick instead of continued HeavyBuzz, this causes the effect to feel like it is falling off.  
Finally, a HeavyBuzz on three locations (see [Area Flags](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Area-Flags) for that last line syntax) makes it feel like a 'Stomp finished shudder' across the upper section of the user's body.

Looking back at **mech_stomp.experience** we can see the times of each stomp decrease every couple stomps.


0.0  ->  1.2  
1.2  ->  2.4  
2.4  ->  3.4  
3.4  ->  4.4  
4.4  ->  5.2   
5.2  ->  6.0   
6.0  ->  6.6   
6.6  ->  7.2   
7.2  ->  7.8   
7.8  ->  8.4   
8.4  ->  9.0   
9.0  ->  9.6   
9.6  ->  10.2  
10.2 ->  10.8  
10.8 ->  11.2  

This decreasing timing is to give the user the feeling they are speeding up.  
This accomplishes a second goal however. After the first few steps, the user understands the haptics that are taking place (we aren't varying the effects/patterns used) but by accelerating the pace of the haptics, the effects still feel new.

Lets look at the ending haptics:

**intense.pattern**

		{"time" : 0.0, "sequence" : "ns.buzz", "area": "All_Areas"},
		{"time" : 0.1, "sequence" : "ns.buzz", "area": "All_Areas"},
		*[Repeated ns.buzz on all areas with increasing time delay]*

[FLEXING PECTORALS]

[BUMP SPAM]

[CHEST WASHER]

