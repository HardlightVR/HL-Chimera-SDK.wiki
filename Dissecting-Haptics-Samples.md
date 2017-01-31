This page is for taking apart several provided samples as well as talking about the thoughts behind their creation.

## Experience: MECH STOMP

Mech Stomp is made up of many Left-Right-Repeat individual stomps at decreasing intervals.

**Mech_stomp.experience component**

		{"time" : 0.0, "pattern" : "ns.demos.mech_stomp_left"},  
		{"time" : 1.2, "pattern" : "ns.demos.mech_stomp_right"},  
		[Repeated stomps at decreasing intervals]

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

The general idea here is that it begins in the lower sections and moves up the body. Due to the greater delays the farther the feet, the more it feels like a movement going up the user's body. Due to the use of **ns.sharp_tick** instead of continued **HeavyBuzz**, this causes the effect to feel like it is falling off.  
Finally, a **HeavyBuzz** on three locations (see **[Area Flags](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Area-Flags)** for that last line syntax) makes it feel like a 'Stomp finished shudder' across the upper section of the user's body.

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
		[Repeated ns.buzz on all areas every 0.1 seconds]  

This is about giving the user a strong ending to the effect to simulate flight, tackling something or taking damage. The effect however follows up with a light effect.

**on_fire.pattern**

		{"time" : 0.00, "sequence" : "ns.buzz", "area": "Lower_Ab_Both", "strength" : 0.2},  
		{"time" : 0.10, "sequence" : "ns.buzz", "area": "Mid_Ab_Both", "strength" : 0.2},  
		{"time" : 0.20, "sequence" : "ns.buzz", "area": "Upper_Ab_Both", "strength" : 0.2},  
		{"time" : 0.30, "sequence" : "ns.buzz", "area": "Chest_Both|Back_Both", "strength" : 0.2},  
		{"time" : 0.40, "sequence" : "ns.buzz", "area": "Shoulder_Both", "strength" : 0.2},  
		{"time" : 0.50, "sequence" : "ns.buzz", "area": "Mid_Ab_Both|Upper_Arm_Left", "strength" : 0.2},  
		{"time" : 0.60, "sequence" : "ns.buzz", "area": "Upper_Ab_Both|Upper_Arm_Left|Forearm_Left", "strength" : 0.2},  
		[Many areas with ns.buzz played on low strengths]

This ending is physically very mild through the use of the strength parameter. Part of the reason for this is to taper out off of the intensity of the majority of **mech_stomp.experience**. We don't want to suddenly stop the **HeavyBuzz**, as that sudden absence would 'feel' like an effect tacked onto the end of the experience.

##Mech Stomp Lessons

So what did we learn from mech_stomp.experience?

1. Changing timing does a good job at preventing effects from becoming stale or repetitive.  
2. **[Area Flags](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Area-Flags)** rock. Look at the files and how much more complex they'd have to be without Area Flags.  
3. This experience wouldn't be a very valuable in-game asset. Instead, it's component parts could be utilized effective. For instance, you could connect each side of stomp to the animation rig for when the foot touches down. That way the effect would dynamically adjust depending on the player's input.
4. The strength parameter is a necessary part of accessing lower strength members of each [**effect family**](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/haptic-effects)
5. Sudden stopping of strong effects can feel like something on their own. This is a topic we aim to spend a bit of time researching.

[FLEXING PECTORALS]

[BUMP SPAM]

[CHEST WASHER]

