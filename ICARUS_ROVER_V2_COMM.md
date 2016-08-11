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
| 1 | Packet Length | Length of packet in bytes |
| 2 | Packet Type | Type of Packet (enum).  See: |


### UDP Messages