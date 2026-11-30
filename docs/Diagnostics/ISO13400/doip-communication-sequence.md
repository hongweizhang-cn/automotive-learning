# DoIP Communication Sequence

## 1. Introduction

DoIP (Diagnostics over Internet Protocol) provides a mechanism for carrying automotive diagnostic messages over IP-based networks.

Understanding the overall architecture is only the first step. For software design and troubleshooting, it is equally important to understand the actual communication sequence between a Diagnostic Tester and a vehicle.

A typical DoIP diagnostic session consists of the following stages:

1. Vehicle discovery.
2. TCP connection establishment.
3. Routing activation.
4. Diagnostic message exchange.
5. Diagnostic response handling.
6. Connection termination.

This document explains the purpose and responsibilities of each stage.

**Reference:** ISO 13400-2:2019.

## 2. Overall Communication Lifecycle

The following diagram illustrates a typical diagnostic communication lifecycle.

```text
+------------------+                  +------------------+
| Diagnostic Tester|                  | Vehicle DoIP     |
|                  |                  | Entity           |
+--------+---------+                  +--------+---------+
         |                                     |
         |                                     |
         |  1. Vehicle Discovery (UDP)         |
         |------------------------------------>|
         |                                     |
         |  Vehicle Identification Response   |
         |<------------------------------------|
         |                                     |
         |                                     |
         |  2. TCP Connection Establishment    |
         |====================================>|
         |                                     |
         |  TCP Connection Established        |
         |<====================================|
         |                                     |
         |                                     |
         |  3. Routing Activation Request      |
         |------------------------------------>|
         |                                     |
         |  Routing Activation Response       |
         |<------------------------------------|
         |                                     |
         |                                     |
         |  4. Diagnostic Message              |
         |------------------------------------>|
         |                                     |
         |  Diagnostic Message Acknowledgement|
         |<------------------------------------|
         |                                     |
         |  Diagnostic Response               |
         |<------------------------------------|
         |                                     |
         |                                     |
         |  5. Additional Diagnostic Messages |
         |<---------------><-------------------|
         |                                     |
         |                                     |
         |  6. TCP Connection Termination      |
         |====================================>|
         |                                     |
         +-------------------------------------+
```

The diagram is a simplified logical sequence. Actual message exchanges depend on the requested diagnostic operation, the DoIP implementation, and the applicable protocol requirements.

## 3. Stage 1: Vehicle Discovery

### 3.1 Purpose

Before starting diagnostic communication, the tester needs to identify the target vehicle and discover its DoIP communication endpoint.

Vehicle discovery uses UDP-based communication.

Unlike TCP, UDP does not require a connection to be established before a datagram can be exchanged.

This makes UDP suitable for discovery and identification operations.

### 3.2 Typical Discovery Operations

The discovery process may involve:

- Vehicle Identification Request.
- Vehicle Identification Response.
- Vehicle Announcement.

A simplified request-response sequence is shown below:

```text
Diagnostic Tester                    Vehicle DoIP Entity
       |                                      |
       |  Vehicle Identification Request     |
       |------------------------------------->|
       |                                      |
       |  Vehicle Identification Response    |
       |<-------------------------------------|
       |                                      |
       |  Vehicle information                 |
       |                                      |
```

A vehicle may also announce its availability through a Vehicle Announcement message.

The tester can use the received information to identify the vehicle and prepare for a diagnostic connection.

### 3.3 Information Obtained During Discovery

Depending on the discovery message and protocol requirements, the tester may obtain information such as:

- Vehicle identification information.
- DoIP entity information.
- Entity status information.
- Further information required to establish diagnostic communication.

The tester should validate the received information before using it to establish a connection.

### 3.4 Engineering Considerations

When implementing vehicle discovery, consider:

- UDP socket configuration.
- Local and remote IP addresses.
- Destination and source ports.
- Broadcast or unicast communication behavior.
- Message parsing and validation.
- Handling multiple vehicle announcements.
- Timeout and retry behavior.
- Duplicate or unexpected discovery messages.

Discovery should be treated as a separate functional module rather than being mixed with TCP diagnostic communication.

## 4. Stage 2: TCP Connection Establishment

### 4.1 Purpose

After identifying the target DoIP entity, the tester establishes a TCP connection for diagnostic communication.

TCP provides:

- Reliable data delivery.
- Ordered byte-stream communication.
- Connection establishment and termination.
- Retransmission and flow control.

Unlike UDP, TCP is connection-oriented.

### 4.2 TCP Three-Way Handshake

The TCP connection is established through the standard TCP three-way handshake.

```text
Diagnostic Tester                    Vehicle DoIP Entity
       |                                      |
       |  SYN                                 |
       |------------------------------------->|
       |                                      |
       |  SYN-ACK                             |
       |<-------------------------------------|
       |                                      |
       |  ACK                                 |
       |------------------------------------->|
       |                                      |
       |       TCP Connection Established     |
       |                                      |
```

This process establishes a TCP connection between the tester and the DoIP entity.

However, a successful TCP connection does not necessarily mean that diagnostic routing is available.

Routing activation is a separate DoIP protocol operation.

## 5. Stage 3: Routing Activation

### 5.1 Purpose

Routing activation establishes the diagnostic communication relationship between the tester and the DoIP entity.

It is an important step between TCP connection establishment and diagnostic message exchange.

The tester sends a Routing Activation Request, and the DoIP entity evaluates the request and returns a Routing Activation Response.

### 5.2 Communication Sequence

```text
Diagnostic Tester                    Vehicle DoIP Entity
       |                                      |
       |  Routing Activation Request         |
       |------------------------------------->|
       |                                      |
       |  Validate request                    |
       |  Check activation conditions         |
       |                                      |
       |  Routing Activation Response        |
       |<-------------------------------------|
       |                                      |
       |  Routing activation result           |
       |                                      |
```

The response indicates whether the routing activation request has been accepted or rejected.

The tester should interpret the response according to the applicable protocol requirements.

### 5.3 Routing Activation and Logical Addressing

The routing activation process involves the tester's logical address and the DoIP entity's routing activation handling.

The logical address identifies the diagnostic communication participant. It is not the same as the tester's IP address.

Routing activation also establishes the protocol context required for subsequent diagnostic communication.

### 5.4 Important Distinction

The following two operations must not be confused:

| Operation | Purpose |
|---|---|
| TCP Connection Establishment | Establishes the transport-layer connection. |
| Routing Activation | Establishes the DoIP diagnostic routing relationship. |

A TCP connection can exist without a successfully activated diagnostic routing relationship.

This distinction is important when analyzing connection failures.

## 6. Stage 4: Diagnostic Message Exchange

### 6.1 Purpose

After routing activation is accepted, the tester can exchange diagnostic messages with the target ECU through the DoIP entity.

DoIP carries diagnostic messages between the tester and the intended target.

The diagnostic payload typically contains UDS messages.

For example, the tester may request ECU identification information using a UDS service.

### 6.2 Diagnostic Request Flow

A simplified diagnostic request sequence is shown below:

```text
Diagnostic Tester        Vehicle DoIP Entity           Target ECU
       |                         |                         |
       |  DoIP Diagnostic Msg    |                         |
       |------------------------>|                         |
       |                         |                         |
       |                         |  Forward diagnostic     |
       |                         |  request                 |
       |                         |------------------------>|
       |                         |                         |
       |                         |  Process UDS request    |
       |                         |                         |
       |                         |  UDS response           |
       |                         |<------------------------|
       |                         |                         |
       |  DoIP Diagnostic Msg    |                         |
       |<------------------------|                         |
       |                         |                         |
```

The exact internal forwarding path depends on the vehicle architecture.

For example, the DoIP entity may communicate with the target ECU through a central gateway and another in-vehicle network.

### 6.3 DoIP Diagnostic Acknowledgement

DoIP provides diagnostic message acknowledgement mechanisms.

After receiving a diagnostic message, the DoIP entity can return a DoIP-level acknowledgement or negative acknowledgement, depending on the processing result and protocol conditions.

This acknowledgement is different from the UDS response generated by the target ECU.

It is important to distinguish the two:

| Message | Layer | Meaning |
|---|---|---|
| DoIP Diagnostic Message Acknowledgement | DoIP | Indicates the DoIP-level handling result of the diagnostic message. |
| UDS Positive Response | UDS | Indicates that the requested diagnostic service was processed successfully. |
| UDS Negative Response | UDS | Indicates that the diagnostic request was rejected or could not be processed at the UDS level. |
| DoIP Diagnostic Message Negative Acknowledgement | DoIP | Indicates a DoIP-level problem with diagnostic message handling. |

A successful DoIP acknowledgement does not necessarily mean that the UDS service itself has completed successfully.

For example:

1. The DoIP entity receives a valid diagnostic message.
2. The DoIP entity accepts the message and returns a positive DoIP acknowledgement.
3. The target ECU processes the UDS request.
4. The target ECU returns a UDS negative response because the requested operation is not permitted.

In this situation, DoIP message handling can be successful while the diagnostic service itself fails.

This distinction is essential when debugging diagnostic communication.

## 7. Stage 5: Diagnostic Response Handling

### 7.1 UDS Response

After processing the diagnostic request, the target ECU generates a UDS response.

The response is transported back to the tester through the vehicle network and DoIP entity.

The tester then interprets the response according to the UDS service definition.

### 7.2 Positive and Negative Responses

UDS defines positive and negative diagnostic responses.

A positive response indicates successful processing of the requested service.

A negative response indicates that the request could not be processed as requested.

Common reasons for negative responses include:

- Service not supported.
- Sub-function not supported.
- Incorrect message length or invalid format.
- Conditions not correct.
- Request sequence error.
- Security access denied.
- Request out of range.

The exact negative response behavior depends on the UDS service and applicable requirements.

### 7.3 Response Timing

Diagnostic communication is subject to timing requirements.

A tester must consider the response timing behavior defined by the applicable diagnostic and transport protocols.

For example, some diagnostic operations may take longer than others.

A robust implementation should distinguish between:

- Network communication timeout.
- TCP connection failure.
- DoIP protocol-level timeout or error handling.
- UDS response timeout.
- Diagnostic operation that requires additional time.

Do not treat every timeout as the same type of failure.

## 8. Stage 6: Connection Termination

After diagnostic operations are completed, the tester may terminate the TCP connection.

TCP connection termination is handled by the TCP protocol.

A simplified termination sequence is shown below:

```text
Diagnostic Tester                    Vehicle DoIP Entity
       |                                      |
       |  FIN                                 |
       |------------------------------------->|
       |                                      |
       |  ACK                                 |
       |<-------------------------------------|
       |                                      |
       |  FIN                                 |
       |<-------------------------------------|
       |                                      |
       |  ACK                                 |
       |------------------------------------->|
       |                                      |
       |       TCP Connection Closed          |
       |                                      |
```

The exact sequence and timing depend on TCP connection state and the implementation.

A DoIP implementation should also handle unexpected connection termination, communication errors, and cleanup of associated routing activation state according to the applicable requirements.

## 9. Combined Sequence: From Discovery to UDS Response

The following sequence combines the major stages into one logical view.

```text
Tester                 DoIP Entity             Gateway / ECU
  |                         |                         |
  |                         |                         |
  |--- Vehicle Discovery -->|                         |
  |<-- Vehicle Response ----|                         |
  |                         |                         |
  |                         |                         |
  |------ TCP Connect ----->|                         |
  |<----- TCP Connected ----|                         |
  |                         |                         |
  |-- Routing Activation -->|                         |
  |<-- Activation Result ---|                         |
  |                         |                         |
  |                         |                         |
  |--- UDS Request -------->|                         |
  |                         |--- Forward Request ---->|
  |<-- DoIP ACK ------------|                         |
  |                         |                         |
  |                         |<-- UDS Response --------|
  |<-- UDS Response --------|                         |
  |                         |                         |
  |                         |                         |
  |------ TCP Close ------->|                         |
  |                         |                         |
```

This is a conceptual overview rather than a complete normative message sequence. Some operations, such as discovery, connection setup, and diagnostic communication, may vary depending on the tester, vehicle implementation, and diagnostic scenario.

## 10. Common Troubleshooting Scenarios

Understanding the communication sequence helps narrow down the location of a failure.

| Symptom | Possible Area to Investigate |
|---|---|
| Vehicle cannot be discovered | UDP configuration, network connectivity, discovery request format, announcement handling. |
| Vehicle responds to discovery but TCP connection fails | IP reachability, TCP port configuration, server availability, firewall or network restrictions. |
| TCP connection succeeds but routing activation fails | Routing activation request, logical address, activation type, DoIP entity state, protocol-specific conditions. |
| Routing activation succeeds but diagnostic request fails | DoIP message format, source/target logical addresses, routing behavior, target ECU availability. |
| DoIP acknowledgement is received but UDS response is negative | UDS service support, diagnostic session, security access, ECU operating conditions. |
| No UDS response is received | ECU processing, gateway forwarding, response routing, diagnostic timing, network errors. |
| Connection terminates unexpectedly | TCP errors, connection management, network instability, server-side connection handling. |

The troubleshooting process should follow the protocol layers instead of immediately assuming that every failure is caused by the ECU.

## 11. Engineering Considerations for Software Implementation

When implementing a DoIP stack, the communication lifecycle should be reflected in the software architecture.

### 11.1 Separate Communication Modules

A possible modular design is:

| Module | Responsibility |
|---|---|
| UDP Discovery | Sends and receives discovery-related messages. |
| TCP Connection Manager | Establishes and manages TCP connections. |
| DoIP Message Parser | Parses and validates DoIP headers and payloads. |
| Routing Activation Manager | Processes routing activation requests and responses. |
| Diagnostic Message Handler | Handles diagnostic message transport and acknowledgements. |
| Diagnostic Router | Forwards messages to the appropriate diagnostic destination. |
| Connection State Manager | Maintains communication and connection states. |

These modules are logical design responsibilities. They do not necessarily need to be implemented as separate processes or libraries.

### 11.2 Explicit State Management

Avoid implementing the communication lifecycle as a collection of unrelated flags.

A state machine makes the expected transitions easier to understand and test.

A simplified conceptual state model is:

```text
          +----------------+
          | Disconnected   |
          +-------+--------+
                  |
                  | TCP Connected
                  v
          +----------------+
          | TCP Connected  |
          +-------+--------+
                  |
                  | Routing Activation Request
                  v
          +----------------+
          | Activation     |
          | Pending        |
          +-------+--------+
                  |
                  | Activation Accepted
                  v
          +----------------+
          | Diagnostic     |
          | Communication |
          +-------+--------+
                  |
                  | Connection Closed / Error
                  v
          +----------------+
          | Disconnected   |
          +----------------+
```

This is a simplified software design model, not a complete list of normative DoIP states.

### 11.3 Message Validation

The implementation should validate:

- DoIP protocol header.
- Protocol version information.
- Payload type.
- Payload length.
- Message-specific fields.
- Logical addresses.
- Message validity under the current communication state.

Validation should happen before a message is passed to higher-level processing modules.

### 11.4 Layered Error Reporting

Error reporting should preserve the origin of the failure.

For example, a TCP connection failure should not be reported as a UDS negative response.

Similarly, a DoIP diagnostic message acknowledgement should not be treated as the final result of a UDS operation.

This separation improves logging, debugging, and automated test analysis.

## 12. Key Takeaways

The DoIP communication lifecycle can be understood as two major phases:

**Phase 1 — Vehicle Discovery and Connection Preparation**

- Discover the vehicle through UDP.
- Obtain the information required to identify the DoIP entity.
- Establish a TCP connection.
- Perform routing activation.

**Phase 2 — Diagnostic Communication**

- Send DoIP diagnostic messages containing UDS requests.
- Receive DoIP-level acknowledgements.
- Forward requests to the target ECU.
- Receive UDS responses.
- Handle diagnostic errors and communication failures.
- Terminate the connection when appropriate.

The most important engineering distinction is that TCP connection establishment, DoIP routing activation, DoIP message acknowledgement, and UDS diagnostic response are four different concepts.

Understanding their responsibilities and sequence is fundamental to implementing, testing, and troubleshooting a DoIP communication stack.

## 13. References

- ISO 13400-2:2019 — Road vehicles — Diagnostic communication over Internet Protocol (DoIP) — Part 2: Transport protocol and network layer services.
- ISO 14229 series — Road vehicles — Unified Diagnostic Services (UDS).
- TCP/IP protocol specifications.

For exact message formats, payload types, response codes, state conditions, and timing requirements, refer to the applicable official standards.