[Under Construction]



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