RossCrypt1 is an unconventional encryption system that doesn't use CSA or DES or another encryption algorithm. Because of that, it is possible to descramble RossCrypt1 encrypted channels only through the Stream Relay. RossCrypt1 is supported in OSCam-Emu r785 and later.

### Configuring RossCrypt1

RossCrypt1 needs a modified channel list, but it doesn't need any keys in the SoftCam.Key file or any other special configuration. To learn how to enable the Stream Relay and configure it for use with RossCrypt1 channels, jump to the [Stream Relay configuration](https://github.com/oscam-emu/oscam-patched/wiki/Stream-Relay-config) page.

~~Optionally, you can add the RossCrypt1 caid `A101` and the `A101:000000` to the caid and ident tab of the Emu reader respectively. This is not a requirement as Rosscrypt1 doesn't send any ECM's and it's only used to "trick" OSCam so it doesn't produce an error message in the log.~~ Oscam will continue to "complain" anyway, so there is no need to do this at all.