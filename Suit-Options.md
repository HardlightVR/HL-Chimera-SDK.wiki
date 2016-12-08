**Suit options are found on the `NSManager` prefab object.**

#### Auto-Reconnect
Sometimes life gets in the way. If the suit disconnects during play, because of a loose cable, someone tripping, etc., 
enable this option. The system will attempt to reconnect to the suit periodically if the connection is lost. 

#### Mock
If you don't have a physical suit, enable this option so that the system doesn't bother trying to find one. 

#### Override Port / Port Name
If the system is unable to detect the correct serial port, specify the correct port here. For example, if the suit is listed as "Arduino Micro (COM5)" in Device Manager, write COM5 in the box and check *Override Port*. The system will then use this port for communication. 