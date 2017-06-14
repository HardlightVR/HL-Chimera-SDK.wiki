# General Suit Troubleshooting

* Are the suit's power and data cables plugged into the suit?  
* Are the cables plugged into the computer?  
* Is there any visible physical damage to the data or power cable?  
* Is the NullSpace Service running? Does it show the green+yellow icon?    
* Did each of the suit's pads vibrate on when powered?  
* Have you attempted using a different USB data cable? (heavy pressure can damage a data cable)

### Reset the suit  
This is a first catch-all solution to non-hardware problems. It will not fix all problems, but it is critical to determine if it is a hardware or software problem.  
**Procedure:** 
1. Unplug both cables.
2. Plug in the **power** cable (power __must__ be plugged in first).
3. Plug in the **data** cable.

2-5 seconds after receiving power, the suit should play a start-up routine demonstrating all of the suits are adequately powered.

## One or more pads do not work

If the suit does not vibrate each pad upon powering, or if a particular pad is nonfunctional, it is likely fixable.  
We recommend using the [Haptics Explorer's drawing mode](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Haptics-Explorer) to diagnose which pads are problematic. Once it is confirmed to be a hardware problem, email lucian@nullspacevr.com.

## Pads are mixed up

Say you attempt to play a sequence on AreaFlag.Forearm_Right and the Lower_Abs_Left goes off, this is a config file fix.  
Use the [Haptics Explorer's drawing mode](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Haptics-Explorer) to determine which pads are corresponding to incorrect regions and email casey@nullspacevr.com  

## Frequent Reconnects

You may notice that the suit appears to disconnect (a flicker if viewing the Suit icon in Unity). This may be caused by sending too much data to the suit at once.  

Additionally, make sure that the Micro USB connection to the suit is secure.

Please report frequent disconnects to casey@nullspacevr.com.