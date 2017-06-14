**Table of Contents**

* [HapticSuit plugin fails to load](#systeminvalidoperationexception)  
* [Imported asset behaves like missing script reference](#imported-haptic-assets-are-missing-script-reference)
* [Hardlight Window Refreshes on Play/Pause](#the-hardlight-editor-window-refreshes-every-time-i-pauseplaystop-a-scene)

# HapticSuit Plugin Fails to Load

This could be a myriad of reasons (because Unreal provides quality errors)

1. Are you using a Blueprint only project?

Our plugin won't work unless it is a C++ project.  
You can easily convert a Blueprint Project to a C++ project.

[Here are some instructions on that](https://wiki.unrealengine.com/How_to_Convert_a_BP/Content_Project_to_a_C%2B%2B_Project_in_8_Steps)

[Under Construction]

Unreal Dev Kit specific problems

Quick notes:
Merge the Binaries like suggested in the readme
If you don't - it'll either crash the service (if you are updating)
OR
It'll fail/crash the thing?

Test this.