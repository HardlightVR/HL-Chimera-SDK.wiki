# Purpose
This page digs into the common checklist for when haptics are not behaving as anticipated.

**Table of Contents**

* [Ghost Effect](#Ghost-Effect) - an effect playing after it should have ended.  
* [Effect Variance](#haptic-effect-varies-slightly-on-each-play) - An effect varies slightly on each play.  
* [Haptics Interrupting One Another](#later-haptic-effects-are-disrupting-prior-effects) - Learn about later effects disrupting duration effects.

## Ghost Effect

Did a location (perhaps a shoulder pad) on the suit play an unwanted effect?

More likely - did a pad seem to stay on after the effect should've ended, playing the desired effect ad-nauseum almost as if the SUIT IS HAUNTED?! This effect is known as a ghost. It occurs when a halt command was not received by the suit, resulting in an infinite-play.  

This problems is caused by the suit losing connection and a corresponding halt command is not sent, leading to an effect to play endlessly.

Most recently, our Service 0.2.0 solved a major type of ghost (known as Poltergeist) which was caused by pings to the suit not being batched.

If you experience this to an excessive degree, send an email to casey@nullspacevr.com or message him in Slack.

### Fixes
These are temporary holdover fixes.

* Play another effect - if you play an effect on the 'haunted pad', when it completes the new effect, it will exorcise the ghost.
* Call ClearAll() from on NS Manager - this will disrupt ALL active effects and less preferred.
* Run the Service Test Command - Right click the icon and select 'Test Suit'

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