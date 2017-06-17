
# Introduction

This section will dig into getting Unreal haptics working. It's pretty easy overall. However, I'll take the kid gloves off at points and lay down more complex subjects (but Unreal is all about the sudden increase in complexity). I'll label those sections for if you don't need to dig deep down into potential haptic approaches.

# Seeing Plugin Content  
A first step is to enable display of Plugin content.

Select View Options and 'Show Plugin Content'

Now you should be able to see HapticSuit Content which contains haptic assets and other helpful elements.

# Basic Haptic Helper

Included in the Chimera 0.2.3 Distribution is a simple Actor that helps out with your scene.

You can find it in the HapticSuit Content folder.

Drag one into each of your scenes with Haptic Content.

## Features

* Displays connectivity info On Begin Play  
* Provides a bool for disabling displaying the connectivity  
* Ends all running haptics on End Play (so when you stop playing or change scenes, haptics are cleaned up)

# Playing Basic Effects

Step 1. In a blueprint graph, drag an EXEC pin and pick the node [Create and Play Haptic Sequence/Pattern/Experience].  
Step 2. Select an asset for it to play.  
Step 3 (Sequences only). Select an Area for it to play on. (To play a sequence on multiple areas, check out Playing Complex Effects  
Step 4 (optional). Lean back and sip some iced lemonade as you bask in the rich texture of VR haptics.

# Playing Complex Effects 
**[Kid Gloves Off]**

You can create Handles and tell them to play. The blueprint function library combines those steps for ease of use.

You can use the [Create Sequence Handle] node and then use the returned Playback Handle's [Play] node to begin a haptic effect.  
The Create Sequence Handle also accepts an int32 which can take a Bitmask allowing you to select multiple areas fairly easily. You can construct a Bitmask of the areas you want but it isn't as pretty. We'll aim to expand that and update this later.

**[Kid Gloves On]**

# Stopping Existing Effects

You can stop an existing effect by using a returned Playback Handle. Just save a reference to the Playback Handle and call the [Stop] node or the [Pause] node.

You can clear out ALL haptics by using the general [Clear All Haptics]. Do note, this will break all your existing handles. So don't try to do anything fancy with your handles after.

# Using HDFs

An important part of Unreal is that it uses a more standalone asset compared to the older JSON approaches. It constructs references to other existing assets. You'll need to [import HDF assets](Unreal-Asset-Importing).

You can hold references to them.