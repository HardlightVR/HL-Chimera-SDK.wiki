This section covers  
* Setting up the suit in its entirety
* [Common troubleshooting](#troubleshooting)

## Hardlight Runtime
### Step 1: Ensure the Hardlight Runtime is up to date and enabled

* If you were specified to use a particular version, use that one, otherwise use the most up to date.  
* To check for updates, right click on HardlightControl icon and select Updates -> Check now.
* Make sure you have the latest FTDI drivers: [**Here**] (https://www.ftdichip.com/Drivers/VCP.htm) 

For more information on the service: check the [**Readme**](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/blob/master/README.md).

### Step 2: Enable the Runtime.
* The runtime is automatically enabled upon installation, but will not be enabled automatically after a reboot.
* Right click the HardlightControl icon and select the [Enable Runtime] option to enable the Runtime. A green icon indicates an enabled runtime; white indicates disabled.

### Step 3: Plug and Power the Suit
Current versions of the suit require 2 things:  

1. Power [must be plugged in first on MarkII suits]
2. Data

You have been provided with:  

1. A power adapter for the suit (5V/4A Adapter)  
2. A USB data cable

### Step 3A: Powering the Suit  

* Plug the power adapter into an outlet
* Plug the round end of the power adapter into the back & bottom of the suit.  
* Wait for the wake-up routine as it activates each pad in turn on the suit.

### Step 3B: Data for the Suit  

* Plug the data cable into the suit
* Plug the large USB end of the data cable into the computer.  


### Step 4: Test the Suit using Software  
There are many ways to test the suit.  
HardlightControl has an option [Test Everything]. This will play a simple effect on each pad.
You can also use the Haptics Explorer.

* The source for the HapticExplorer is included in the Unity SDK .unitypackage.  
* A standalone built version of the HapticExplorer is included in the Unreal SDK.  

Once you have confirmed the suit works, feel free to begin your application.

## ====Troubleshooting====

### My computer crashed (Blue Screen of Death) when I unplugged the suit  
This is a driver issue. You must have version 2.12.28 or later of FTDI drivers.
You can update your driver through Windows; the simplest method is:
- Verify that the Runtime is disabled
- Open Device Manager
- Expand `Ports (COM & LPT)` 
- Connect suit to computer, and then right click on the entry that appears (should be named like `USB Serial Port (COM[n])`)
- Select properties
- Select `Driver` tab
- Select Update Driver
- Reboot

### The tray icon is green but it isn't detecting the suit/working.
**First, verify that power and data are plugged in correctly**

This is likely a HardlightControl/Runtime problem.  


* Press Ctrl+Shift+Esc to open the task manager.  
* Navigate to the Processes Tab. Click More Details on the bottom (Don't click Fewer Details)  
* Select a process and press 'H' on your keyboard to cycle through Processes that start with H
* Confirm both Hardlight Tray Icon and HardlightService exist.  
* Navigate to the Services Tab.  
* Press 'H' to find 'Hardlight VR Runtime' and confirm it is in the Running status.  

If each of these processes & services are in the appropriate states and you're still having problems, [**contact us**](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Contact-Us).  

Attempt to end the process of HardlightService. This should set the 'Hardlight VR Runtime' to Stopped.

### The tray icon is white and will not turn green when I enable the Runtime
This most likely means the Runtime is crashing. 

- Close any running games that use the Hardlight SDK
- Quit HardlightControl (right click the icon -> Exit)
- Navigate to the Hardlight VR installation directory (most likely `C:\Program Files (x86)\Hardlight VR\Hardlight Runtime`)
- Double click HardlightService.exe, verify that it launches and runs
- If yes, close it and you should be good to open HardlightControl.exe
- If it crashes, see if hardlight_service.log contains any recent errors (search 'error')
- Try deleting the folder inside `%ProgramData%\boost_interprocess`
- Try restarting your computer
- If these steps fail, email casey@hardlightvr.com:
    - the hardlight_service.log
    - right click HardlightPlatform.dll -> Properties -> Details, and send the "Product version" field.