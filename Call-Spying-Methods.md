There are two supported methods in which you can spy on existing calls, ChanSpy and ExtenSpy. Both options will allow you to spy on the audio coming in and out on the call channel.

## ChanSpy
This applies to both inbound (from device) and outbound (from PBX) channels. Currently only PJSIP channels are supported since there is generally a PJSIP channel involved in a call.

## ExtenSpy
ExtenSpy only spies on outbound (from PBX) extension channels. In this mode, you will not be able to spy on calls made from user devices.


While spying, the following actions may be performed:

Dialing '#' cycles the volume level.

Dialing '*' will stop spying and look for another channel to spy on.

Dialing a series of digits followed by '#' builds a channel name.