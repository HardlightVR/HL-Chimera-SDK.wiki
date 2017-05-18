[Under Construction]

## We encountered a ghost (an effect continued after it should have ended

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

## Can't connect to suit

* Are the suit's power and data cables plugged in?
* Is the NullSpace Service running?
* Is the NullSpace service icon Green?
* Did the suit [vibrate all motors on startup?](pad-malfunctioning) 

#### Reset the suit
This is a catch-all solution.
Unplug both cables and then plug in the power cable, **followed by** the data cable. 

Indication that motors are functional is given by the startup sequence, which will trigger every motor on the suit sequentially.