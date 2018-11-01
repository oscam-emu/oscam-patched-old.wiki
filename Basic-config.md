OSCam-Emu creates a virtual card reader (Emu) which is configured automatically. If an Emu reader is already present in your "oscam.server" file, it will be used instead. You may save the default reader configuration with the webif and then modify it to your own liking.

OSCam-Emu does not require, but will make use of a key file if available. The key file must be named "SoftCam.Key".
The key file is searched in the OSCam config folder (where oscam.conf is located) and also in "/var/keys". On non Android and non Apple (iOS and macOS) systems, a key file can be compiled into the OSCam-Emu binary and used independently of the external "SoftCam.Key" file.

### Note: You should only have one Emu reader in your setup!!!

Creating and using more than one Emu readers at the same time can cause unpredictable behavior. In addition there is no benefit in having more than one Emu readers, as every one of them would read the same "SoftCam.key" file and share the exact same keys.

If dvbapi is activated, the "delayer" option is forced to have a value of at least 60 when the Emu reader is enabled. This is to avoid freezes/crashes because of too fast ecm responses.