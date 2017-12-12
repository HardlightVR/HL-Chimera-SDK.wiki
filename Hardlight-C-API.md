The Hardlight C API is the lowest layer that a developer may interact to create haptic effects. Various wrappers around this functionality exist, e.g. the Unity SDK and the Unreal Engine plugin. Those wrappers provide higher level functionality and abstractions such as [patterns and impulses](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/terminology). 

If you are writing bindings for a language other than `C#` or `C++`, or you'd like to create your own abstractions, this is a quick overview of the API.

## Core abstractions
### HLVR_System
System is the main context used to interact with the Hardlight runtime. High level actions such as suspending execution of effects and fetching runtime info live here.

_Instantiating a system in C_ 
```c++
//make sure supplied headers are compatible with our lib
assert(HLVR_Version_IsCompatibleDLL()); 

HLVR_System* system = nullptr;
if (HLVR_OK(HLVR_System_Create(&system))) { 
    //system was successfully created. 
}
//<snip> initialize rest of your game..

//free resources allocated to system, closing connection to runtime and invalidating existing effects
HLVR_System_Destroy(system);
```


### HLVR_Event
Events are the primary way to interact with Hardlight-compatible devices. For example, we have `DiscreteHaptic`, `BufferedHaptic`, `BeginAnalogAudio`, and `EndAnalogAudio`. These events can be parameterized to achieve different effects. Every parameter will have a default value, so you only need to specify those that differ from default.

_Requesting a 'click' on chest_left and chest_right_
```c++
//store your regions somewhere
std::vector<uint32_t> regions = {hlvr_region_chest_left, hlvr_region_chest_right};

HLVR_Event* event = nullptr;
if (HLVR_FAIL(HLVR_Event_Create(&event, HLVR_EventType_DiscreteHaptic))) { //out of memory?? }

//set the waveform property. Note choice of SetInt matches the _Int suffix on the HLVR_EventKey
HLVR_Event_SetInt(event, HLVR_EventKey_DiscreteHaptic_Waveform_Int, HLVR_Waveform_Click);

//set the target property, which comes in two flavors: regions or nodes. Here we target regions because we don't 
//care about any particular device, we just want haptics on someone's chest!
HLVR_Event_SetUInt32s(event, HLVR_EventKey_Target_Regions, regions.data(), regions.size());

// <snip> send to timeline..
//make sure to cleanup the event
HLVR_Event_Destroy(event);
```

### HLVR_Timeline
A timeline is a time-ordered container of events. Once you have built a timeline, you can use it to create an effect in the system. 

### HLVR_Effect
An effect is a series of one or more events playing in the system. Effects can be played, paused, and reset. You may also retrieve information about effects, such as their total duration or current timestamp. Right now, effects can only be created from timelines.
