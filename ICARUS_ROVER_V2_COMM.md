# Communications
## IP Scheme

|         Device                |        Description          |           Default IP Address   |
|:----------------------------:|:----------------------------:|:----------------------------:|
| RoverRouter1                 |  Onboard Router              |  LAN: 10.0.0.1 |
| ControlModule1               |  ControlModule1              |  10.0.0.128 |
| ControlModule2               |  ControlModule2              | 10.0.0.110 |
| RosMaster                    |                              | 10.0.0.111 |

## Message Specification
[message.xml](https://github.com/dgitz/icarus_rover_v2/blob/gpio_board/src/Communication/Message%20Generation/message.xml)

### Serial Messages
All Serial Messages will be structured by the following:

| Byte Index | Byte Value | Description |
|:----------:|:----------:|:--------------------------------:|
| 0 | 0xAB | Start Delimiter |
| 1 | Packet Type | Type of Packet (enum).  See: Not included in Checksum|
| 2 | len | Length of packet in bytes.  The packet length at this byte index is 0 and for every byte after increments. Not included in Checksum|
| 3->len | Packet Data | Packet Data.  See: |
| len+1 | Checksum | 



### UDP Messages
UDP Message -> ROS Topic
 * RemoteControl
 * ArmControl

ROS Topic -> UDP Message:
 * icarus_rover_v2::device
 * icarus_rover_v2::diagnostic
 * icarus_rover_v2::resource

