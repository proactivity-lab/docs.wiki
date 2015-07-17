# Abstract
This page describes the serial protocol(with possible modifications and additions) derived from the TinyOS HDLC-like protocol. There are 3 types of packets currently defined: acknowledged packets(ackpacket), acknowledgement packets(ack) and unacknowledged packets(noackpacket).

# Dispatcher
The first byte of the packet is the dispatcher ID. This is used to determine the contents of the packet. The most common use case is to transport ActiveMessage packets over a serial link. ActiveMessage packets have the dispatcher ID 0. TinyOS additionally defines dispatcher identifiers 1, 2 and FF.

# Default configuration

In the default configuration PC sends acknowledged packets and waits for an acknowledgement from the device. If an acknowledgement is not received in (implementation specific?) milliseconds, the PC repeats the packet 10? times.

Serial connection baud rate is 115200 and character configuration is 8N1 (8 data bits, no parity, 1 stop bit).

In the default configuration the embedded device sends noackpackets.

The default TinyOS serial component does not implement support for receiving noack packets, which get silently dropped. (SerialForwarder support for receiving ackpackets needs to be verified).

# Packets

## Ackpackets
### Raw data
```
__________________________________
| | | | |                   |  | |
| | | | |                   |  | |
|_|_|_|_|___________________|__|_|
 F P S D      Payload        CR F

F       = Framing byte, denoting start of packet: 0x7E
P       = Protocol byte: 0x44
S       = Sequence number byte: 0x00-0xFF
D       = Packet format dispatch byte: 0x00-0xFE
Payload = Data payload
CR      = Two-byte CRC from P to end of payload (Little-endian)
F       = Framing byte denoting end of packet: 0x7E
```
### Dispatcher ID=0 ActiveMessage
```
______________________________________________
| | | | |  |  | | | |                   |  | |
| | | | |  |  | | | |                   |  | |
|_|_|_|_|__|__|_|_|_|___________________|__|_|
 F P S D DD SS L G A    Payload          CR F

F       = Framing byte, denoting start of packet: 0x7E
P       = Protocol byte: 0x44
S       = Sequence number byte: 0x00-0xFF
D       = Packet format dispatch byte: 0x00
DD      = Destination (Big-endian): 0x0000-0xFFFF
SS      = Source (Big-endian): 0x0000-0xFFFF
L       = Payload length
G       = AM group: 0x00-0xFF
A       = AM ID: 0x00-0xFF
Payload = Data payload
CR      = Two-byte CRC from P to end of payload (Little-endian)
F       = Framing byte denoting end of packet: 0x7E
```
**Examples**
```
(1) 7E 44 27 00 00 00 00 00 02 00 89 03 01 1B EF 7E
```