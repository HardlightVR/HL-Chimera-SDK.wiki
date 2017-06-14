# Summary

This document aims to hit all of the common troubleshooting problems in getting a UE4 work environment up and running. We won't dig into the specifics of getting UE4 itself working because that would require a team of writers and result in a rather thick novel.

This will go over the 'fall through' cases if you missed a step in the [**Unreal Readme**](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Unreal-Readme).

# Table of Contents

* [HapticSuit plugin fails to load](#hapticsuit-plugin-fails-to-load)  
* [Haptics don't work!](#haptics-dont-work)  
* [Start with Basic Troubleshooting](#basic-troubleshooting)  

* [Service deactivates and doesn't play haptics](#service-reverts-to-inactive-mode)  


# HapticSuit Plugin Fails to Load

This could be a myriad of reasons (because Unreal provides quality errors)

1. Are you using a Blueprint Project?

Our plugin won't work unless it is a C++ project.  
You can easily convert a Blueprint Project to a C++ project.  
[Here are some instructions on that](https://wiki.unrealengine.com/How_to_Convert_a_BP/Content_Project_to_a_C%2B%2B_Project_in_8_Steps).

2. Does your Project have a Binaries folder?

Your project might look a bit like this:

```
YourProject /
	Build
	Config
	Content
	..etc.
	Plugins
		HapticSuit <-- the Hardlight Plugin
```

If this is the case, you missed Step 2 in the included [**Unreal Readme**](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Unreal-Readme). Go follow it!

3. Does your Engine have a Binaries folder?

If you are compiling from source, you might need to add the Plugin to your source version of Unreal.

If this is the case please [contact us](contact-us) or [leave feedback](https://docs.google.com/a/nullspacevr.com/forms/d/e/1FAIpQLSe3aVFxPJRbj9XVhiZpYxSq26RN9yWumBUu0rCacjCu-XkFwQ/viewform)

# Haptics Don't Work

## Basic Troubleshooting

The first step to things not working is to follow the [basic troubleshooting](Suit-Troubleshooting) (such as cables coming unplugged or getting damaged). If the tray icon's Test Routine successfully plays on the suit, skip this step.

## Service Reverts to Inactive Mode

Is the NullSpace Service (the little white/green tray icon) switching from the active (Green) mode to the inactive (White) mode when you attempt to run commands?

This is likely the result of incorrect DLLs or non-updated DLLs. Try downloading the newest version of the service and following step 3 of the [**Unreal Readme**](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Unreal-Readme).

If the problem persists, [contact us](contact-us).
