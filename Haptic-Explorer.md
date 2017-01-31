# Under Construction

The Haptic Explorer is intended as a standalone test bench for playing and testing haptics.

# Quick Explanation
Top Left: Haptic Packages. Groups of different haptics. Click the folder icon to open the directory.
Right Half: All the files in the selected. Green = sequence, Blue = pattern, Yellow = experience. Click the icon to open the file. Reload scene to test changes.
Bottom Left: Testing options and buttons. 

* Green box plays its haptic on pads it touches (control with arrows)
* You can click pads to toggle them from being played when a Sequence button is played

The full source of the Haptic Explorer is provided in the NullSpace Unity SDK.

# Packages
The top left area of the Haptic Explorer shows the different Haptic Packages accessible in the StreamingAssets.

Click on one of these to open that package. The Haptic Explorer will remember the last package opened and will return to that if possible.
You can click on the folder button to directly open that directory.

# Package Contents
The right half of the Haptic Explorer is dedicated to individual files within the selected package.

There are three types of files included - Experiences, Patterns and Sequence. To learn more about Sequences, Patterns and Experiences [**check out the terminology page**](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/terminology)

* Experience - Yellow buttons, galaxy icon
* Pattern - Blue buttons, 3 stars icon
* Sequence - Green buttons, single star icon

You can click on each file to play it on the connected suit.  
Sequence files will play on all of the selected pads (configurable in the bottom left area)

You can also open the source of a file by pressing the star, stars or galaxy icon.


## Validity Checking
A haptic file representation will turn red when played if the file is invalid.

# Suit Panel
The bottom left half is dedicated to suit display and testing options.

## Testing Options

### [Stop All Haptics]
Stops all haptics that are currently playing. Good if you accidentally set a duration for like 5 hours.
### [Massage
Starts or Stops the green collider box from massing up and down on the suit.
### Select All Areas
Selects each area on the suit. Selected areas control which pads a played Sequence (green button) is play. (Faster than clicking each pad individually)
### [Select No Areas]
Unselect each area on the suit. Great for testing if a specific pad is working. (Faster than clicking each pad individually)
### [Quit]
Self Explanatory
### [Enable Tracking]
Enables the hidden Tracking Widget & tracking communications with more advanced suits
### [Disable Tracking]
Disables and hides the Tracking Widget. This turns off tracking communication with more advanced suits.
### Green Haptic Collider
Can be moved around using the arrow keys (or Massage button). When it collides with a pad, it will play the sequence listed on the green box.
### Suit Status Indicator
This will update whether or not the suit is currently connected. A new approach to checking this is coming in the future, but this should work for now.



