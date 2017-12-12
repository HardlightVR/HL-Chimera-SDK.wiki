## Core abstractions
### HLVR_System
System is the main context used to interact with the Hardlight runtime. High level actions such as suspending execution of effects and fetching runtime info live here.

_Instantiating a system in C_ 
```c++
assert(HLVR_Version_IsCompatibleDLL()); //make sure supplied headers are compatible with our lib

HLVR_System* system = nullptr;
if (HLVR_OK(HLVR_System_Create(&system))) { 
    //system was successfully created. 
}
```

_Instantiating a system in C++_
```c++
auto system = hlvr::system::make();
if (!system) {
    std::cout << system.error().what();
}
```

 

### HLVR_Event
Events are the primary way we interact with Hardlight-compatible devices. For example, we have `DiscreteHaptic`, `BufferedHaptic`, `BeginAnalogAudio`, and `EndAnalogAudio`. These events can be parameterized to achieve different effects.

### HLVR_Timeline
A timeline is a time-ordered container of events. Once you have built a timeline, you can use it to create an effect in the system. 

### HLVR_Effect
An effect is a series of one or more events playing in the system. Effects can be played, paused, and reset. You may also retrieve information about effects, such as their total duration or current timestamp. Right now, effects can only be created from timelines.
