# General Suit Troubleshooting

* Are the suit's power and data cables plugged into the suit?  
* Are the cables plugged into the computer?  
* Is there any visible physical damage to the data or power cable?  
* Is the NullSpace Service running? Does it show the green+yellow icon?    
* Did each of the suit's pads vibrate on when powered?  
* Have you attempted using a different USB data cable? (heavy pressure can damage a data cable)

### Reset the suit
This is a first catch-all solution to non-hardware problems. It will not fix all problems, but it is critical to determine if it is a hardware or software problem.
**Procedure:** Unplug both cables and then plug in the power cable, **followed by** the data cable. 

2-5 seconds after receiving power, the suit should play a start-up routine demonstrating all of the suits are adequately powered.

## One or more pads do not work

If the suit does not vibrate each pad upon powering, or if a particular pad is nonfunctional, it is likely fixable.
We recommend using the [Haptics Explorer's drawing mode](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Haptics-Explorer) to diagnose which pads are problematic. Once it is confirmed to be a hardware problem, email lucian@nullspacevr.com.

## Pads are mixed up

Say you attempt to play a sequence on AreaFlag.Forearm_Right and the Lower_Abs_Left goes off, this is a config file fix. 
Use the [Haptics Explorer's drawing mode](https://github.com/NullSpaceVR/NullSpace-Chimera-SDK/wiki/Haptics-Explorer) to determine which pads are corresponding to incorrect regions and email casey@nullspacevr.com

## We encountered a ghost (an effect continued after it should have ended)

Did a location (perhaps a shoulder pad) on the suit play an unwanted effect?

More likely - did a pad seem to stay on after the effect should've ended, playing the desired effect ad-nauseum almost as if the SUIT IS HAUNTED?! This effect is known as a ghost. It occurs when a halt command was not received by the suit, resulting in an infinite-play.  

This problems is caused by the suit losing connection and a corresponding halt command is not sent, leading to an effect to play endlessly.

Most recently, our Service 0.2.0 solved a major type of ghost (known as Poltergeist) which was caused by pings to the suit not being batched.

If you experience this to an excessive degree, send an email to casey@nullspacevr.com or message him in Slack.

### Fixes
These are temporary holdover fixes.

* Play another effect - if you play an effect on the 'haunted pad', when it completes the new effect, it will exorcise the ghost.
* Call ClearAll() from on NS Manager - this will disrupt ALL active effects and less preferred.
* Run the Service Test Command - Right click the icon and select 'Test Suit'