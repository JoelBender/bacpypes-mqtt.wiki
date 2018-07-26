# BACpypes-MQTT

## Design Considerations

These are the design considerations:

1. Leverage the experience with micro protocols first introduced with BACnet/IP

   The binary message formats used in BACnet/IPv4 are BACnet/IPv6 very successful
   and well known to the BACnet community.

2. Apply common practices for topic names and expectations.

   MQTT provides the concepts of a **topic** and **message** but does not
   specify the organization of topics or a message format, this project provides
   both.

3. Apply a very simple communications model, the broker is a hub and the clients
   are Ethernet connections, essentially Ethernet LAN Emulation (ELANE)

Without the concept of BBMDs or foreign devices there is no need for forwarding
messages or maintaining the original source of a broadcast request as it
hops from BBMD to BBMD.  There are also no messages for maintaining broadcast
distribution tables or foreign device registration, so BACnet/MQTT is
significantly simpler than BACnet/IP.

## Lexicon

MQTT is a client/server, publish/subscribe protocol running over TCP/IP, or
the less common variant MQTT-SN that runs over UDP.  The server is called a
**broker**, and messages are published by clients to **topics**.  Clients
subscribe to a topic to receive the messages that have been published to that
topic.

In MQTT there is no restriction on what topics clients use for classifying
their messages, nor is there a restriction on what topics clients may subscribe.
Some broker implementations provide that type of additional access control
as an added feature.

BACnet/MQTT clients are called **virtual network nodes**, or simply nodes,
and a family of related topics is a **virtual network**.

BACnet/MQTT specifies a naming convention topics so that nodes have well
known places to publish messages.  The topic names consist of a **network name**,
followed by slash '/', followed by a lower case hex encoded **node address**.
The network name is configurable so a single broker can serve more than one
virtual network.

The virtual network has a **broadcast address** and the **client addresses**
which are all the same length and distinct.  The length of the address is
6-octets following the ELANE design, and there are no other client address
constraints (other than making sure it is not in conflict with the virtual
network broadcast address).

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

| Field | Length | Content | Description |
|---|---|---|---|
| BVLC Type: | 1-octet | X'84' | BVLL for BACnet/MQTT |
| BVLC Function: |  1-octet | X'00' | BVLC-Result |
| BVLC Length: | 2-octets | X'000C' | Length, in octets, of the BVLL message |
| Source-Virtual-Address: | 6-octets |
| Result Code: | 2-octets | X'0000' |  Successful completion

### Poll BVLPDU

A poll message is broadcast to determine if a dynamically assigned network
address is in use.  If there is a client that is already using the proposed
address it responds by broadcasting an `Online` message.  When the `Online`
message is received by the client proposing to use the address, it randomly
picks a different address and repeats the process.

| Field | Length | Content | Description |
|---|---|---|---|
| BVLC Type: | 1-octet | X'84' | BVLL for BACnet/MQTT |
| BVLC Function: | 1-octet | X'01' | Poll |
| BVLC Length: | 2-octets | X'000A' | Length, in octets, of the BVLL message |
| Source-Virtual-Address: | 6-octets |

### Online BVLPDU

This message is broadcast when a client is ready to process BLVPDUs and in
response to a `Poll` message if the address is already in use.

| Field | Length | Content | Description |
|---|---|---|---|
| BVLC Type: | 1-octet | X'84' | BVLL for BACnet/MQTT |
| BVLC Function: | 1-octet | X'02' | Online |
| BVLC Length: | 2-octets | X'000A' | Length, in octets, of the BVLL message |
| Source-Virtual-Address: | 6-octets  |

### Offline BVLPDU

This message is broadcast when the client is shutting down and will no longer
be processing BLVPDUs.

| Field | Length | Content | Description |
|---|---|---|---|
| BVLC Type: | 1-octet | X'84' | BVLL for BACnet/MQTT |
| BVLC Function: | 1-octet | X'03' | Offline |
| BVLC Length: | 2-octets | X'000A' | Length, in octets, of the BVLL message |
| Source-Virtual-Address: | 6-octets  |

### Lost Connection BVLPDU

This message is the "last will and testament" that is broadcast by the broker
on behalf of a client that has lost its connection with the broker.

| Field | Length | Content | Description |
|---|---|---|---|
| BVLC Type: | 1-octet | X'84' | BVLL for BACnet/MQTT |
| BVLC Function: | 1-octet | X'04' | Lost Connection |
| BVLC Length: | 2-octets | X'000A' | Length, in octets, of the BVLL message |
| Source-Virtual-Address: | 6-octets |

### Original Unicast BVLPDU

This message contains a unicast BACnet NPDU between clients.  It is never
sent to the virtual network broadcast address.

| Field | Length | Content | Description |
|---|---|---|---|
| BVLC Type: | 1-octet | X'84' | BVLL for BACnet/MQTT |
| BVLC Function: | 1-octet | X'05' | Original Unicast |
| BVLC Length: | 2-octets | L | Length, in octets, of the BVLL message |
| Source-Virtual-Address: | 6-octets |
| BACnet NPDU: | Variable length |

### Original Broadcast BVLPDU

This message contains a broadcast BACnet NPDU from a client to all of the other
connected clients participating in the same network.  It is never sent to
a specific client.

| Field | Length | Content | Description |
|---|---|---|---|
| BVLC Type: | 1-octet | X'84' | BVLL for BACnet/MQTT |
| BVLC Function: | 1-octet | X'06' | Original Unicast |
| BVLC Length: | 2-octets | L | Length, in octets, of the BVLL message |
| Source-Virtual-Address: | 6-octets |
| BACnet NPDU: | Variable length |

