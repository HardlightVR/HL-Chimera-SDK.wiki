# Purpose
This page exists to dig into the common checklist to go through when a haptic file or asset is not behaving as anticipated.

[Link-name2](## Haptic Effect varies slightly on each play.)

## Haptic Effect varies slightly on each play.

Lets say you have a HapticSequence in Unity, or a Blueprint Haptic in Unreal.
You tell this effect to play.

It feels & sounds like
Buzzzzzz-Cli-buzzzzzz

Good. Now we play it again.
Buzzzzzz-Clicbuzzzzzz

Hmm, that seems a bit different. Why is that?

Well, the truth of the matter is that because of the software communication and physical hardware, individual haptic effects are not deterministic. This means that they will not always play the exact same way. It takes time to communicate to the hardware and the physical orientation of the motor might not be in the same location as the prior play. This will result in a slight delay or a difference in physical sensation.

The good news is that the human body is a terrible physical listening device most of the time. Unless an effect is finely played with no additional stimulus, the user will likely NEVER notice this. The added good news is that this limitation likely works in your favor. Users become fatigued to repeated haptic effects and slight variations could naturally improve the variation reducing fatigue rates. This is something we aim to research in the future.

## Later Haptic Effects are Disrupting Prior Effects

Say you have a pair of sequences

**Sequence A**
````
{"sequence": 
[	
	{"time" : 0.0, "effect" : "hum", "duration" : 3.0},
	{"time" : 1.0, "effect" : "click", "duration" : 0.0}
]
}
````

and another sequence like this

**Sequence B**
````
{"sequence": 
[	
	{"time" : 0.0, "effect" : "hum", "duration" : 3.0},
]
}
````

Sequence A will play out like this:

````
T=0      T=1
HUUMMMMM-Click-
````

Sequence B will play out like this:

````
T=0      T=1      T=2      T=3
HUUMMMMMMMMMMMMMMMMMMMMMMMMMMM
````

These two sequences will produce VERY different behavior. That is because within a sequence, a new effect will step on a previous effect. We view this as a bug and intend to fix it in the future. This behavior is easy to identify in this case, but it can sneak into a pattern or experience that has many components with time offset information. If you're experiencing a loss of intended haptics, take a bit to examine for this problem.