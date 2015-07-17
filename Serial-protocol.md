# Abstract
This page describes the serial protocol(with possible modifications and additions) derived from the TinyOS HDLC-like protocol. There are 3 types of packets currently defined: acknowledged packets(ackpacket), acknowledgement packets(ack) and unacknowledged packets(noackpacket).

# Dispatcher
The first byte of the packet is the dispatcher ID. This is used to determine the contents of the packet. The most common use case is to transport ActiveMessage packets over a serial link. ActiveMessage packets have the dispatcher ID 0. TinyOS additionally defines dispatcher identifiers 1, 2 and FF.

# Default configuration

In the default configuration PC sends acknowledged packets and waits for an acknowledgement from the device. If an acknowledgement is not received in (implementation specific?) milliseconds, the PC repeats the packet 10? times.

Serial connection baud rate is 115200 and character configuration is 8N1 (8 data bits, no parity, 1 stop bit).

In the default configuration the embedded device sends noackpackets.

The default TinyOS serial component does not implement support for receiving noack packets, which get silently dropped. (SerialForwarder support for receiving ackpackets needs to be verified).