# Odin protocol
This wiki covers information about `Odin` protocol.

## Handshake
To perform a handshake, you need to send "ODIN", and check if response is "LOKE".

## Defaults
* fileTransferSequenceTimeout = 30000;
* fileTransferPacketSize = 131072; 
* fileTransferSequenceMaxLength = 800;

## Packets
### Begin Session
Write: `0x64(Session) 0x0(Begin) 0x4(Length) 0x4(Protocol Version)` \
Read: `0x64(Session) 0x0(Unknown)` \
If Unknown is not 0:
* fileTransferSequenceTimeout = 120000;
* fileTransferPacketSize = 1048576; 
* fileTransferSequenceMaxLength = 30;
* Send `0x64(Session) 0x5(FilePartSize) 0x100000(Packet Size)`
* Read `0x64(Session) 0x0(Unknown)`
  * If Unknown is not 0, throw an error.
### End Session
Write: `0x67(End Session) 0x0(NoReboot)` -or- `0x67(End Session) 0x1(Reboot)` \
Read: `0x67(End Session) 0x0(Unknown)`
