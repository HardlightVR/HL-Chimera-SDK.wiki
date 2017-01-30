This section covers  
* Setting up the suit in it's entirety
* Common troubleshooting

## NullSpace Service
### Step 1: Ensure the NullSpace Service is up to date and running.  
If you were specified to use a specific version, use that one, otherwise use the most up to date.  
The service does not yet automatically update. You can check the version by right clicking the trap icon and selecting the [Version Info] option.  
For more information on the service: check the [Readme](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/blob/master/README.md).

### Step 2: Enable the Service.
* The service does not automatically run or automatically enable. This is temporary while we ensure stability of the service before we make it run and enable on boot.
* Right click the tray icon and select the [Enable Suit] option to enable the Service. The icon will be white while the service is not enabled and green while it is enabled.

### Step 3: Plug and Power the Suit
Current versions of the suit require 2 things:  

1. Power
2. Data

You have been provided with:  

1. An extension cord  
2. A power adapter for the suit (5V/.5A Adapter)  
3. A USB to Micro USB data cable  
4. A USB to USB data cable extender (male-female ends)  

### Step 3A: Powering the Suit  

* Plug the power adapter into the extension cord.  
* Plug the extension cord into an outlet.  
* Plug the round end of the power adapter into the back & bottom of the suit.  
* Wait for the wake-up routine as it activates each pad in turn on the suit.

### Step 3B: Data for the Suit  

* Plug the data extender into the USB to Micro USB data cable.  
* Plug the large USB end into the computer.  
* Plug the micro USB end into the back & bottom of the suit.  

**Note**: You must plug the power in before you plug in the data for software to work. This is a temporary issue and will be resolved in the future.

### Step 4: Test the Suit using Software  
There are many ways to test the suit.  
The tray icon has an option [Test Suit]. This will play a simple effect on each pad.
You can also use the [HapticExplorer](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Haptic-Explorer).

* The source for the HapticExplorer is included in the Unity SDK .unitypackage.  
* A standalone built version of the HapticExplorer is included in the Unreal SDK.  

Once you have confirmed the suit works, feel free to begin your application.

## ====Troubleshooting====