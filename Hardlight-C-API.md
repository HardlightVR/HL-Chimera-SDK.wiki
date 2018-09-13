The Hardlight C API is the lowest layer that a developer may interact with to create haptic effects. Various wrappers around this functionality exist, e.g. the Unity SDK and the Unreal Engine plugin. Those wrappers provide higher level functionality and abstractions such as [patterns and impulses](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/terminology). 

If you are writing bindings for a language other than `C#` or `C++`, or you'd like to create your own abstractions, this is a quick overview of the API.

***Note***: if you attempt to play an effect immediately after initializing the HLVR_System, it may not be transmitted and will likely not play. You should wait a few hundred milliseconds before transmitting a timeline. This is usually only an issue in simple test applications; game engines often specify different hooks for loading VS using plugins, so there will be sufficient delay already introduced. 


## Error handling
Almost all API calls (except for `HLVR_Version_*` calls and `*_Destroy(ptr)` calls) return an `HLVR_Result` status code.

_To obtain a simple success/fail result_
```c++
HLVR_Result sc = HLVR_SomeCall();
if (HLVR_OK(sc)) { /* was successful */ } 
if (HLVR_FAIL(sc)) { /* was not successful */ }
```

All error codes are listed in `HLVR_Errors.h`.
Currently, required pointer arguments are checked for `nullptr` and associated API calls will return `HLVR_Error_NullArgument`.

**For brevity the following code examples will not check the returned status codes.**


## Core abstractions


### HLVR_System
System is the main context used to interact with the Hardlight runtime. High level actions such as suspending execution of effects and fetching runtime info live here.

_Setting up the system_ 
```c++
//make sure supplied headers are compatible with our lib
assert(HLVR_Version_IsCompatibleDLL()); 

HLVR_System* system = nullptr;
HLVR_System_Create(&system);

//<snip> initialize rest of your game..

//free resources allocated to system,
//closing connection to runtime and invalidating existing effects
HLVR_System_Destroy(system);
```

_Suspending/resuming/canceling all haptics_
```c++
//HLVR_System* system is in scope

//game was paused, better stop haptics as well
HLVR_System_SuspendEffects(system);

//<snip> user pressed play

HLVR_System_ResumeEffects(system);

//<snip> user changed levels
HLVR_System_CancelEffects(system); //all existing effects are invalidated
```

### HLVR_Event
Events are the primary way to interact with Hardlight-compatible devices. For example, we have `DiscreteHaptic`, `BufferedHaptic`, `BeginAnalogAudio`, and `EndAnalogAudio`. These events can be parameterized to achieve different effects. Every parameter will have a default value, so you only need to specify those that differ from default.

_Requesting a 'click' on chest_left and chest_right_
```c++
//store your regions somewhere
std::vector<uint32_t> regions = {hlvr_region_chest_left, hlvr_region_chest_right};

HLVR_Event* event = nullptr;
HLVR_Event_Create(&event, HLVR_EventType_DiscreteHaptic);

//set waveform property. Choice of SetInt matches the _Int suffix on the HLVR_EventKey
HLVR_Event_SetInt(event, HLVR_EventKey_DiscreteHaptic_Waveform_Int, HLVR_Waveform_Click);

//set target property, which comes in two flavors: regions or nodes. 
//here we target regions because we don't care about any particular device
HLVR_Event_SetUInt32s(event, HLVR_EventKey_Target_Regions_UInt32s, regions.data(), regions.size());

// <snip> send to timeline..
//make sure to cleanup the event
HLVR_Event_Destroy(event);
```

### HLVR_Timeline
A timeline is a time-ordered container of events. Once you have built a timeline, you can use it to create a controllable effect in the system. 

_Adding events to a timeline_
```c++
HLVR_Timeline* timeline = nullptr;
HLVR_Timeline_Create(&timeline);

//add foo event at 0 seconds
HLVR_Timeline_AddEvent(timeline, 0.0 /*seconds*/, fooEventPtr);

//add bar event at half a second
HLVR_Timeline_AddEvent(timeline, 0.5 /*seconds*/, barEventPtr);

//transmit the timeline, creating an effect in the system
HLVR_Timeline_Transmit(timeline, systemPtr, effectPtr);

HLVR_Timeline_Destroy(timeline);
```

### HLVR_Effect
An effect is a series of one or more events playing in the system. Effects can be played, paused, and reset. You may also retrieve information about effects, such as their total duration or current timestamp. Right now, effects can only be created from timelines.

_Creating an effect from a timeline_
```c++
HLVR_Effect* effect = nullptr;
HLVR_Effect_Create(&effect);

//HLVR_Timeline* timelinePtr is in scope
//HLVR_System* systemPtr is in scope
HLVR_Timeline_Transmit(timelinePtr, systemPtr, effect);

//<snip> control the effect..

HLVR_Effect_Destroy(effect);
```

_Control an effect_
```c++
//HLVR_Effect* effect is in scope

//A freshly created effect will be 'idle' by default - not playing
HLVR_Effect_Play(effect); //actively tell it to play

//for example, rain effect is on repeat every 3 seconds..
HLVR_Effect_Reset(effect); //we can reuse it (scrub back to beginning)
HLVR_Effect_Play(effect);  //then play again

//done with the effect
HLVR_Effect_Destroy(effect); //will play until completion; call reset or pause beforehand to stop it
```

_Get information about an effect_
```c++
//HLVR_Effect* effect is in scope
HLVR_EffectInfo info;
HLVR_Effect_GetInfo(effect, &info);
float duration = info.Duration; //in seconds
float elapsed = info.Elapsed; //in seconds
if (info.PlaybackState == HLVR_EffectInfo_State_Playing) {
    //hooray!
}
```





