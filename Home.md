# BACpypes-MQTT

## Design Considerations

These are the design considerations:

1. Leverage the experience with microprotocols first introduced with BACnet/IP

The binary message formats used in BACnet/IPv4 are BACnet/IPv6 very successful
and well known to the BACnet community.

2. Apply common practices for topic names and expectations.

MQTT provides a "topic" and "message" but does not specify a topic or message
format, this project provides both.

Without the concept of BBMDs or foreign devices there is no need for forwarding
messages or maintaining the original source of a broadcast request as it
hops from BBMD to BBMD.  There are also no messages for maintaining broadcast
distribution tables or foreign device registration, so BACnet/MQTT is
significantly simpler than BACnet/IP.

## Topic Design

BACnet/MQTT provides a convention for naming topics so that clients have well
known places to publish messages.  By convention, messages that are published 
to topics are **not** retained by the broker.

The BACnet/MQTT topic names consist of a configuration network name, followed
by slash '/', followed by a hex encoded address.  The network name
is configurable so a single broker can serve more than one virtual network.

The virtual network has a **broadcast address** and the **client addresses**
which are all the same length and distinct.  The length of the address is
currently 6-octets, and there are no other client address constraints (other
than making sure it is not in conflict with the virtual network broadcast
address).

The current broadcast address is 0x800000000000, matching the "flavor" of the
broadcast VMAC address.  All F's is also a consideration.

## BVLL Protocol

The essential core of the BACnet/MQTT is the exchange of unicast and broadcast
BACnet NPDUs, without complexity of having multple intervening special purpose
devices such as BBMDs.  Borrowing from BACnet/IP, the `OriginalUnicastNPDU`
and `OrginalBroadcastNPDU` are the wrappers around NPDUs.  The other messages
are to maintain knowledge of the other virtual network participants.

To "broadcast a message" means to publish a message on the topic corresponding
to the broadcast address for the virtual network.  To "unicast a message" means
to publish a message on the topic corresponding to the specific client.

### BVLPDU

BVLPDUs are divided into two pieces, the BVLCI which is identical with all
messages and the payload which varies by message.

#### BVLCI Type

All BVLPDUs have a leading type octet 0x84.

#### BVLCI Function

The function is a single octet referencing the message.

#### BVLCI Length

The length field is a two-octet unsigned integer.

#### BVLCI Address

The address field contains the n-octet source address of the message.  The
source address is used to identify the source of the message rather than
relying on the MQTT library to provide the topic name and then being
required to parse it.

### Result BVLPDU

The result message contains a 2-octet unsigned result code.  There are currently
no result codes defined.

### Poll BVLPDU

A poll message is broadcast to determine if a dynamically assigned network
address is in use.  If there is a client that is already using the proposed
address it responds by broadcasting an `Online` message.  When the `Online`
message is received by the client proposing to use the address, it randomly
picks a different address and repeats the process.

### Online BVLPDU

This message is broadcast when a client is ready to process BLVPDUs and in
response to a `Poll` message if the address is already in use.

### Offline BVLPDU

This message is broadcast when the client is shutting down and will no longer
be processing BLVPDUs.

### Lost Connection BVLPDU

This message is the "last will and testament" that is broadcast by the broker
on behalf of a client that has lost its connection with the broker.

### Original Unicast BVLPDU

This message contains a unicast BACnet NPDU between clients.  It is never
sent to the virtual network broadcast address.

### Original Broadcast BVLPDU

This message contains a broadcast BACnet NPDU from a client to all of the other
connected clients participating in the same network.  It is never sent to
a specific client.

