For BISS2, a new mode of operation is also supported. In this mode, the control world (CW) is not constant, but it changes over time. To find new control worlds, ECM and EMM packets are transmitted in the stream. Like in other crypto systems, ECM keys are used to find new CWs, and EMM keys are used to find new ECM keys.

***

### Syntax for ECM Keys in SoftCam.Key

ECM keys for BISS2 mode CA consist of two identifiers called _original network id_ (or _onid_ for short) and _entitlement session id_ (or _esid_ for short). ECM keys also have two possible parities, "00" or "01". The actual key is 16 bytes in length and is used for decrypting the control worlds via the AES128 algorithm.

For signaling BISS2 mode CA ECM keys a new identifier 'G' is used and the syntax is the following:

	G <onid><esid> <parity> <key>

Where:  

	onid    (2 bytes) :  Original network id (4 hex digits).
	esid    (2 bytes) :  Entitlement session id (4 hex digits).
	parity   (string) :  Can be '00' or '01'.
	key    (16 bytes) :  The ECM key.

Examples:  

	G 00010020 00 11223344556677881122334455667788 ; ECM key
	G 00010020 01 80706050403020108070605040302010 ; ECM key


***

### Syntax for EMM Keys

BISS 2 mode CA EMM keys are RSA Private keys (2048 bits) which are stored in external PEM files and are loaded when OSCam-Emu starts. They must be placed in the same folder as the SoftCam.Key lies and must be named like "biss2_private_XX.pem", where XX is a 2 digit number from 00 to 15. Currently a maximum of 16 RSA/EMM keys are supported, but the number can be increased if necessary.

RSA/EMM keys are stored internally in OSCam-Emu and are not saved in SoftCam.Key. The content of the PEM file (the actual key) is not visible to the user, since there is no need for that.

For each RSA key a unique 8 byte identifier is calculated. The identifier is called _entitlement key id_ (_ekid_ for short) and should not be confused with the _esid_ used for ECM keys. The _ekid_ is also present in the EMM packets of the transport stream and determines which RSA key was used when encrypting the ECM keys.

In order the user to tell which RSA keys has, every ekid (and thus RSA key) available is listed under the Emu reader entitlements list in the webif.





