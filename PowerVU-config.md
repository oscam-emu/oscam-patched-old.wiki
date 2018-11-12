##  November 2018 update - Attention!

From Emu version r775 and on, in order PowerVu to work properly, you need to tell OSCam to skip the checksum test for CWs.  
This can be done by one of the following ways:

A. Edit every Emu reader separately with one of these ways:

1. Delete you current Emu reader and let OSCam-Emu create a new one for you, with all necessary settings.
2. Add the `0E00:000000` string in the _**Skip CWs checksum test only for**_ option under the general reader settings.
3. Add the `disablecrccws_only_for = 0E00:000000` directive in the _**oscam.server**_ file under the Emu reader section.

IMPORTANT: You have to do this change for every Emu reader you have configured for PowerVu.

B. Edit the global OSCam configuration with one of these ways:

1. Add the `0E00:000000` string in the _**Skip CWs checksum test only for**_ option under the global config settings.
2. Add the `disablecrccws_only_for = 0E00:000000` directive in the _**oscam.conf**_ file under the global section.

***

## Syntax for ECM Keys in SoftCam.Key
	
	P <groupid><srvid> <key number> <key>

Where:  

	groupid   (2 bytes) :  Any 4 hex digits of your choice. Groups must be unique. Leading zeros are optional.
	srvid     (2 bytes) :  Service id of channel in hex with leading zeros to make 4 hex digits.
	key number (string) :  '00' for even or '01' for odd key.
	key       (7 bytes) :  The ECM key.

Example:  

	groupid    :  1
	srvid      :  25CA
	key number :  00 and 01
	key        :  11223344556677 and 8899AABBCCDDEE
	
	P 0125CA 00 11223344556677
	P 000125CA 01 8899AABBCCDDEE

Example:  

	groupid    :  2
	srvid      :  0034
	key number :  00 and 01
	key        :  00112233445566 and FF22334455AADD
	
	P 00020034 00 00112233445566
	P 0020034 01 FF22334455AADD

***

## Syntax for EMM keys in SoftCam.Key

	P <groupid> <UA> <key>

Where:  

	groupid (2 bytes) :  Any 4 hex digits of your choice. Groups must be unique. Leading zeros are optional.
	UA      (4 bytes) :  The Unique Address of the EMM key.
	key     (7 bytes) :  The EMM key.

Example:

	P 009E 11223344 11223344556677
	P 009E 44332211 22334455667788
	P 0004 22334455 33445566778899
	P 013E 00112233 00112233445566

***

### Note 1
For channels with the same service id, the correct ECM key will be detected automatically, but each key needs a unique groupid. If you need different ECM keys for channels with the same service id, make sure they belong to different groups, like in the example:

	P 009E0234 01 11223344556677
	P 00040234 01 22334455667788
	P 013E0234 01 33445566778899

Duplicate keys (same groupid and same srvid) are not allowed. If there are any duplicates, only the last one in the SoftCam.Key file will be used. This also means that as new ECM keys are found and appended to the file, they will automatically replace earlier keys.

### Note 2
In order the auto update feature to work, the ECM keys must be _seeded_. This is done by entering a dummy ECM key and a corresponding (i.e. with the same group id) EMM key, for example:

	P 00010004 00 00000000000000
	P 00010004 01 00000000000000
	
	P 0001 AABBCCDD 11223344556677

When you tune into the channel with the service id '0004', the auto update function will run. After a while, a new ECM key will be written at the bottom of the SoftCam.Key file. This new ECM key will be used instead of the dummy one when opening the channel. For each service id, a dummy ECM key has to be added. Each EMM key will update _all_ ECM keys in the same group.

### Note 3
Multiple EMM keys are allowed for each group, but there is a maximum number of **32 EMM keys** that will be used when auto updating. When the auto update function runs, the algorithm does not match the group id. This means that these 32 EMM keys are chosen among _all groups_ that have an ECM key with the current channel's service id, and not necessarily from the 'correct' group. The effective number of EMM keys for auto updating is thus **32 per service id (channel)**. This design has two side effects:  
* If there are many EMM keys for each group, there is a chance all 32 EMM keys are chosen from the 'wrong' group. Then the auto update function will never update the ECM keys.
* Since no group id is matched, there is a chance the newly found ECM keys to be written to the 'wrong' group.  

For best results, it is recommended to have **_no more than 10 EMM keys in each group_**, especially if you have many groups in your SoftCam.Key file, and make sure there are **_no EMM keys with the same UA belonging to different groups_**.

***

## Configuring DVB-Api (on compatible devices)

Some receivers support PowerVu through direct DVB-Api decryption. If your device supports it, configure OSCam-Emu as follows:

1) Disable Stream Relay (on by default) through the WebIf:

		WebIf -> Config -> Stream Relay -> Mode
		0 - disabled (use direct DVB-Api decryption)

	or by editing the _oscam.conf_ file:

		[streamrelay]
		stream_relay_enabled = 0
		
2) Select the correct extended CW API:

		Webif -> Config -> DVB-Api -> API for extended CWs
		1 - OE 2.2
		2 - OE 2.0
			
	or by editing the _oscam.conf_ file:
		
		[dvbapi]
		extended_cw_api = 1


***

## Configuring Stream Relay

Some older receivers support PowerVu only through Stream Relay (internal streaming). This setup needs a fast CPU though and not every STB is fast enough. If you cannot fix stuttering with the following guide, likely your CPU is too slow.

For best performance, the "Include ECM in http streams" setting must be enabled. If your image supports it (openpli, openatv), you can find it in OpenWebif -> Settings -> Customize.
	
If the setting is not available, you may need to adjust the "ECM fix delay" setting in OSCam webIf (Config -> Stream Relay). Increase/Lower it until there is no stuttering.

Stream Relay needs an modified channel list. Edit your channel list as following:

1. Go to the OpenWebif and click on the "Stream" button for the channel you want to add.
2. Download and save the .m3u file.
3. Open the .m3u file with a text editor and get the stream link. It looks like this:
	http://stb:8001/1:0:19:0123:3EF:1:C00000:0:0:0:
4. Replace the port (8001) with the relay port (default: 17999) and the host name ("stb") with 127.0.0.1
	http://127.0.0.1:17999/1:0:19:0123:3EF:1:C00000:0:0:0:
5. Add the new stream link to your channel list (for example with DreamBoxEdit)

IMPORTANT:

	Do NOT use the correct Transponder ID/Network ID/Namespace for the stream link.
	Use Transponder ID: "11", Network ID: "22" and Namespace: "33".
	Set Service Type to "1", and enter the correct Service ID for the channel.

Note: 

	When using DreamBoxEdit:
	
	A. Go to the list in the middle "Bouquet details".
	B. Right click on a channel, select "IPTV and other streaming services", select "Add".
	C. Select "DVB/TS".
	D. Chosse a name and use the new stream link as URL.
	E. Use the "Service ID" of the original channel. You can find it in the left list ("Services")