# Communications
## IP Scheme

|         Device                |        Description          |           Default IP Address   |
|:----------------------------:|:----------------------------:|:----------------------------:|
| RoverRouter1                 |  Onboard Router              |  LAN: 10.0.0.1 |
| ControlModule1               |  ControlModule1              |  10.0.0.128 |
| RosMaster                    |                              | 10.0.0.111 |

## Message Specification

### Serial Messages
All Serial Messages will be structured by the following:

| Byte Index | Byte Value | Description |
|:----------:|:----------:|:--------------------------------:|
| 0 | 0xAB | Start Delimiter |
| 1 | len | Length of packet in bytes.  The packet length at this byte index is 0 and for every byte after increments. Not included in Checksum|
| 2 | Packet Type | Type of Packet (enum).  See: Not included in Checksum|
| 3->len | Packet Data | Packet Data.  See: |
| len+1 | Checksum | 



### UDP Messages