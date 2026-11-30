# UDP Discovery and Port Management in DoIP

## 1. Introduction

DoIP uses both UDP and TCP to support different stages of diagnostic communication.

UDP is primarily used for vehicle discovery and identification-related communication, while TCP is used for connection-oriented diagnostic communication.

Understanding the UDP discovery mechanism and port management is important when implementing a DoIP tester or vehicle-side DoIP entity.

Incorrect socket configuration, port handling, or message routing can prevent a tester from discovering a vehicle even when the physical Ethernet connection is working correctly.

This document focuses on:

- UDP-based vehicle discovery.
- Vehicle identification messages.
- Vehicle announcements.
- UDP socket behavior.
- Port management.
- Practical implementation considerations.

**Reference:** ISO 13400-2:2019.

## 2. Why Does DoIP Use UDP for Discovery?

Before diagnostic communication begins, a tester needs to identify the target DoIP entity.

Using TCP for this initial discovery process would require the tester to know the destination endpoint and establish a connection before obtaining the necessary vehicle information.

UDP provides a simpler mechanism for sending discovery requests without first establishing a connection.

The main characteristics of UDP are:

- Connectionless communication.
- Datagram-based transmission.
- No built-in delivery guarantee.
- No built-in retransmission.
- No guarantee of packet ordering.
- Low protocol overhead.

These characteristics make UDP suitable for discovery and announcement mechanisms.

However, an application using UDP must handle packet loss, duplicate messages, unexpected responses, and timeouts where necessary.

## 3. Vehicle Discovery Mechanism

### 3.1 Vehicle Identification Request

A Diagnostic Tester can send a Vehicle Identification Request to discover DoIP entities on the network.

The request is transmitted using UDP.

Depending on the network configuration and applicable protocol requirements, discovery may use broadcast or other supported addressing behavior.

A simplified sequence is:

```text
Diagnostic Tester                  Vehicle DoIP Entity
       |                                     |
       |  Vehicle Identification Request    |
       |------------------------------------>|
       |                                     |
       |  Vehicle Identification Response   |
       |<------------------------------------|
       |                                     |
```

The tester can use the received response to identify the vehicle and obtain relevant communication information.

### 3.2 Vehicle Announcement

A vehicle can also send a Vehicle Announcement message to indicate its availability.

This is useful in scenarios where a tester needs to discover vehicles without continuously sending identification requests.

A simplified sequence is:

```text
Diagnostic Tester                  Vehicle DoIP Entity
       |                                     |
       |                                     |
       |       Vehicle Announcement          |
       |<------------------------------------|
       |                                     |
       |       Process vehicle information   |
       |                                     |
```

The actual transmission conditions and message behavior must follow the applicable ISO 13400 requirements.

### 3.3 Discovery Is Not Diagnostic Communication

It is important to distinguish vehicle discovery from diagnostic communication.

| Discovery | Diagnostic Communication |
|---|---|
| Primarily uses UDP. | Uses TCP for connection-oriented diagnostic communication. |
| Identifies available DoIP entities. | Carries diagnostic messages. |
| Does not require a diagnostic TCP session. | Requires the appropriate TCP connection and routing activation procedure. |
| Handles identification and announcement messages. | Handles diagnostic message transport and related acknowledgements. |

Receiving a Vehicle Identification Response does not mean that a diagnostic session has been established.

The tester must still perform the required connection and routing activation procedures.

## 4. UDP Port Management

### 4.1 Port Number and IP Address

An IP address identifies a network endpoint, while a UDP port identifies an application-level communication endpoint on that host.

A UDP socket is commonly associated with:

- Local IP address.
- Local UDP port.
- Remote IP address.
- Remote UDP port, where applicable.

For example, two different vehicles can use the same UDP port number because they have different IP addresses.

Similarly, two different applications on one host generally cannot bind the same local IP address and UDP port simultaneously unless the operating system and socket configuration explicitly support the required sharing behavior.

### 4.2 DoIP UDP Port

The commonly used DoIP UDP port is **13400**.

The exact port usage, including the destination and source port requirements for individual message types, must be checked against the applicable ISO 13400-2 edition.

Do not assume that every UDP discovery message uses the same source and destination port combination.

A useful way to analyze port behavior is to consider each message direction separately.

| Communication | Items to Verify |
|---|---|
| Tester → Vehicle | Destination IP, destination UDP port, source IP, source UDP port. |
| Vehicle → Tester | Destination IP, destination UDP port, source IP, source UDP port. |
| Vehicle Announcement | Sending endpoint, destination addressing, and receiving socket behavior. |
| Identification Response | Response addressing and the applicable port requirements. |

The port number alone is not enough to determine whether a UDP message will reach the intended application.

### 4.3 Source Port and Destination Port

The source port identifies the sending UDP endpoint.

The destination port identifies the receiving UDP endpoint.

For a discovery request:

```text
+----------------------+       +----------------------+
|   Diagnostic Tester  |       |   DoIP Entity        |
|                      |       |                      |
|  Source IP           |       |  Destination IP      |
|  Source UDP Port     | ----> |  Destination Port    |
|                      |       |                      |
+----------------------+       +----------------------+
```

For a response, the communication direction is reversed.

The tester should process the received datagram using the actual socket and addressing behavior defined for that message type.

A common implementation mistake is to assume that the response must always be sent to a fixed local port without considering the request's source endpoint and the protocol's message-specific requirements.

## 5. UDP Socket Design

### 5.1 Tester-Side Socket

A tester implementation may need to support:

- Sending Vehicle Identification Requests.
- Receiving Vehicle Identification Responses.
- Receiving Vehicle Announcements.
- Processing responses from multiple DoIP entities.
- Handling timeouts and repeated announcements.

A simplified software architecture is:

```text
+-----------------------------------+
|       Diagnostic Application     |
+----------------+------------------+
                 |
+----------------v------------------+
|        Vehicle Discovery Module   |
|                                   |
|  Send Identification Request     |
|  Receive Identification Response |
|  Process Vehicle Announcement    |
|  Validate DoIP Messages          |
+----------------+------------------+
                 |
+----------------v------------------+
|             UDP Socket            |
|                                   |
|  Bind                            |
|  SendTo                          |
|  ReceiveFrom                     |
+----------------+------------------+
                 |
+----------------v------------------+
|              IP Stack             |
+-----------------------------------+
```

The discovery module should be independent of the TCP diagnostic connection manager.

### 5.2 Vehicle-Side Socket

A vehicle-side DoIP entity may need to:

- Listen for discovery requests.
- Process identification requests.
- Generate identification responses.
- Transmit Vehicle Announcement messages when required.
- Validate incoming messages.
- Handle multiple incoming datagrams.

The socket configuration must support the port and addressing behavior required by the applicable standard and network architecture.

### 5.3 Socket Binding and Port Conflicts

When implementing UDP communication, pay attention to socket binding.

For example:

- A socket bound to a specific local IP address receives traffic addressed to that local interface and port.
- A socket bound to a wildcard address may receive traffic addressed to multiple local interfaces, subject to operating-system behavior.
- Multiple sockets attempting to bind the same address and port may encounter a binding conflict.
- Socket-sharing options are operating-system-specific and should not be assumed to be portable.

A tester that needs to receive multiple kinds of discovery messages should define its socket ownership and binding strategy explicitly.

## 6. Broadcast and Unicast Considerations

### 6.1 Broadcast

Broadcast communication can be used to discover DoIP entities on a local network segment when supported by the applicable discovery procedure.

A broadcast request allows a tester to reach multiple potential DoIP entities without knowing each vehicle's IP address in advance.

However, broadcast communication has limitations:

- Broadcast traffic is generally limited to the relevant network segment.
- Routers typically do not forward ordinary local broadcast traffic.
- Network configuration may restrict broadcast transmission.
- Multiple vehicles may respond at approximately the same time.
- The tester must be able to distinguish responses from different entities.

### 6.2 Unicast

Unicast communication sends a datagram to one specific IP address.

It is useful when the tester already knows the target DoIP entity's network address.

Compared with broadcast, unicast can reduce unnecessary network traffic.

### 6.3 Engineering Comparison

| Item | Broadcast | Unicast |
|---|---|---|
| Destination | Multiple potential receivers on a local network segment. | One specific destination. |
| Prior IP Knowledge | Usually not required for initial discovery. | Required. |
| Network Scope | Generally limited to the broadcast domain. | Depends on IP routing and network configuration. |
| Response Handling | May receive responses from multiple entities. | Normally targets one known entity. |
| Typical Use | Initial discovery where supported. | Communication with a known endpoint. |

The actual discovery behavior must follow the message definitions and addressing rules in the applicable standard.

## 7. Handling Multiple Vehicles

A tester may receive discovery responses or announcements from multiple DoIP entities.

The discovery module should therefore maintain a collection of discovered entities rather than assuming that only one vehicle is present.

A possible data structure is:

```c
typedef struct
{
    char ip_address[16];
    unsigned short logical_address;
    unsigned char vin[17];
    unsigned char eid[6];
    unsigned char gid[6];
    unsigned char is_valid;
} doip_vehicle_info_t;
```

This is an illustrative learning structure, not a complete or normative DoIP data model.

A practical implementation should consider:

- Multiple responses from different entities.
- Duplicate announcements.
- Incomplete or invalid information.
- Vehicle information updates.
- Expiration of outdated discovery entries.
- Selection of the intended target vehicle.

The actual fields and validation rules should be aligned with the standard and the intended application.

## 8. UDP Reliability and Timeout Handling

UDP does not guarantee delivery.

A discovery request may be lost, or a response may never reach the tester.

The tester should therefore define an application-level discovery strategy.

Possible considerations include:

- Response timeout.
- Retry interval.
- Maximum retry count.
- Discovery session duration.
- Duplicate response handling.
- Late response handling.
- Invalid packet handling.

For example, a simplified discovery procedure could be:

```text
+-----------------------------+
| Start Discovery             |
+--------------+--------------+
               |
               v
+-----------------------------+
| Send Identification Request |
+--------------+--------------+
               |
               v
+-----------------------------+
| Wait for Response           |
+--------------+--------------+
               |
       +-------+-------+
       |               |
    Response         Timeout
    Received           |
       |               v
       v        +----------------+
+-------------+ | Retry Allowed? |
| Validate    | +-------+--------+
| Response    |         |
+------+------+     +---+---+
       |             |       |
       v            Yes      No
+-------------+      |       |
| Update      |      v       v
| Vehicle List|  Send Again  Finish
+-------------+
```

This is an example of an application-level design. Retry policies and timeout values should be selected according to the standard requirements and system design.

## 9. Common UDP Discovery Problems

| Symptom | Possible Cause | Investigation |
|---|---|---|
| No vehicle response | Incorrect destination addressing or port. | Verify the request format, IP address, and destination port. |
| Request sent but no packet visible at vehicle | Network or interface issue. | Check Ethernet link, VLAN, IP configuration, and packet capture. |
| Vehicle receives request but does not respond | Invalid request or unsupported discovery behavior. | Check payload type, message structure, and protocol conditions. |
| Vehicle responds but tester does not receive it | Incorrect local binding or response addressing. | Check tester socket binding, local firewall, and packet destination. |
| Multiple responses appear | Multiple DoIP entities or repeated announcements. | Maintain a vehicle discovery list and handle duplicates. |
| Discovery works intermittently | UDP packet loss or unstable network configuration. | Review timeout, retry, broadcast handling, and network load. |
| Port binding fails | Another application already owns the local endpoint. | Inspect existing sockets and the operating-system binding configuration. |

Packet capture tools such as Wireshark are useful for analyzing UDP discovery behavior.

Useful fields to inspect include:

- Source IP address.
- Destination IP address.
- Source UDP port.
- Destination UDP port.
- DoIP payload type.
- DoIP payload length.
- Vehicle identification information.

## 10. Engineering Recommendations

For a maintainable DoIP implementation:

1. Keep UDP discovery independent from TCP diagnostic communication.
2. Centralize UDP port configuration rather than scattering port numbers throughout the code.
3. Validate all received DoIP headers and payloads.
4. Track discovered vehicles using their available identification and network information.
5. Handle duplicate and unexpected UDP messages.
6. Define timeout and retry behavior explicitly.
7. Log source and destination IP addresses and ports.
8. Use packet capture to verify actual network behavior.
9. Separate standard-mandated behavior from implementation-specific socket design decisions.

## 11. Key Takeaways

UDP is an important part of the DoIP communication lifecycle.

Its main role is to support vehicle discovery and related identification communication before a diagnostic TCP connection is established.

The key engineering points are:

- UDP is connectionless and does not guarantee delivery.
- Vehicle Identification Requests and Vehicle Announcements support discovery.
- The commonly used DoIP UDP port is 13400, but individual message port requirements must be verified against the applicable standard edition.
- Source and destination ports must be analyzed for each message direction.
- Broadcast and unicast have different network behaviors.
- A tester should handle multiple discovered vehicles and duplicate messages.
- Socket binding, timeout handling, and packet validation are important implementation concerns.

A correct understanding of UDP discovery and port management is essential for building a reliable DoIP tester and troubleshooting vehicle discovery problems.

## 12. References

- ISO 13400-2:2019 — Road vehicles — Diagnostic communication over Internet Protocol (DoIP) — Part 2: Transport protocol and network layer services.
- RFC 768 — User Datagram Protocol.
- RFC 791 — Internet Protocol.
- RFC 1122 — Requirements for Internet Hosts — Communication Layers.

For normative message structures, port assignments, addressing behavior, and timing requirements, refer to the applicable official ISO 13400 standard.