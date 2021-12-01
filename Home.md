# Odin v3/v4 protocol
This wiki covers information about `Odin v3/v4` protocol.

## Handshake
To perform a handshake, you need to send "ODIN", and check if response is "LOKE".

## Defaults
* fileTransferSequenceTimeout = 30000;
* fileTransferPacketSize = 131072; 
* fileTransferSequenceMaxLength = 800;

## Packets
### Begin Session
Write: `0x64(Session) 0x0(Begin)` -or- `0x64(Session) 0x0(Begin) 0x4(Odin v4)` \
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
### Device Type
Write: `0x64(Session) 0x1(Device Type)` \
Read: `0x64(Session) 0x0(Unknown)`
### Request PIT flash
Write: `0x65(PIT) 0x0(Flash)` \
Read: `0x65(PIT)`
### Begin PIT Flash
Write: `0x65(PIT) 0x2(Begin) <long>(Byte Length)` \
Read: `0x65(PIT)`
### Send PIT data
Write: `<PIT data buffer>` \
Read: `0x65(PIT)`
### End PIT Flash
Write: `0x65(PIT) 0x3(End)` \
Read: `0x65(PIT)`
### Request PIT data dump
Write: `0x65(PIT) 0x1(Dump)` \
Read: `0x65(PIT) <integer>(File Size)`
### Dump PIT data block
One block is 500 bytes. \
Send an empty packet after last block. \
Write: `0x65(PIT) 0x2(FilePart) <integer>(Index)` \
Read: `<PIT data block>`
### End PIT dump 
Identical to End PIT flash. \
Write: `0x65(PIT) 0x3(End)` \
Read: `0x65(PIT)`
### Request file flash
Write: `0x66(File) 0x0(Flash)` \
Read: `0x66(File)`
### Begin file sequence flash
Write: `0x66(File) 0x2(FilePart) <integer>(Byte Length)` \
Read: `0x66(File)`
### Flash file a file part
Sequence count is `fileSize / (fileTransferSequenceMaxLength * fileTransferPacketSize)`. \
Last sequence size is `lastSequenceSize % (fileTransferSequenceMaxLength * fileTransferPacketSize)`. \
Sequence size is `(isLastSequence) ? lastSequenceSize : fileTransferSequenceMaxLength`. \
Use `fileTransferSequenceTimeout` as timeout for IO. \
Send an empty packet for the first file part. \
One file part is 500 bytes long. \
Write: `<File part data>` \
Read: `0x0(File Part) <integer>(Index)`
### End file sequence flash: MODEM
Send an empty packet before and after. \
Write: `0x66(File) 0x03(End) 0x01(Modem/CP) <integer>(Byte Length) 0x0(Unknown) <integer>(Device Type)` \
Read: `0x66(File)`
### End file sequence flash: PHONE
Send an empty packet before and after. \
Write: `0x66(File) 0x03(End) 0x00(Phone/AP) <integer>(Byte Length) 0x0(Unknown) <integer>(Device Type)` \
Read: `0x66(File)`
### Total Bytes
Write: `0x64(Session) 0x0(Begin) 0x2(Total Bytes) <long>(Bytes Length)` \
Read: `0x64(Session) 0x0(Unknown)`
### Enable T-Flash
Write: `0x64(Session) 0x0(Begin) 0x5(T-Flash)` \
Read: `0x64(Session) 0x0(Unknown)`
### NOT CONFIRMED PACKETS
#### Request file dump
Write: `0x66(File) 0x1(Dump)` \
Read: `<unknown>`
