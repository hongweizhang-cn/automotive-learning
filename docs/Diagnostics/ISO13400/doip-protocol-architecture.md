# DoIP Protocol Architecture

## 1. Introduction

Diagnostics over Internet Protocol (DoIP) enables diagnostic communication between external test equipment and vehicle electronic control units (ECUs) through IP-based networks.

Traditional automotive diagnostics commonly rely on CAN-based communication. As vehicle E/E architectures evolve and the number of connected ECUs increases, Ethernet and IP-based communication provide additional bandwidth and networking flexibility for diagnostic applications.

DoIP defines the transport and network-layer services required to carry diagnostic messages over IP networks. It works together with higher-layer diagnostic protocols, such as Unified Diagnostic Services (UDS), rather than replacing them.

This document describes the overall DoIP architecture, its major components, and their responsibilities.

**Reference:** ISO 13400-2:2019.

## 2. High-Level Architecture

A typical DoIP diagnostic environment consists of the following components:

- Diagnostic Tester
- Vehicle DoIP Entity
- Vehicle Ethernet Network
- Central Gateway or Diagnostic Gateway
- Target ECU

The Diagnostic Tester communicates with a DoIP entity in the vehicle through an IP network. The DoIP entity handles DoIP-specific communication and provides the mechanism for routing diagnostic messages to the appropriate destination.

A simplified logical architecture is shown below:

```text
+---------------------------+
|      Diagnostic Tester    |
|                           |
|  Diagnostic Application   |
|  UDS Client               |
|  DoIP Client              |
|  TCP/IP Stack             |
+-------------+-------------+
              |
              | Ethernet / IP
              |
+-------------v-------------+
|       Vehicle Network     |
|                           |
|  +---------------------+  |
|  |    DoIP Entity      |  |
|  |                     |  |
|  |  DoIP Protocol      |  |
|  |  TCP / UDP          |  |
|  +----------+----------+  |
|             |             |
|  +----------v----------+  |
|  | Diagnostic Gateway  |  |
|  +----------+----------+  |
|             |             |
|      Vehicle Network      |
|             |             |
|     +-------+-------+     |
|     |               |     |
|  +--v---+       +---v--+  |
|  | ECU A|       | ECU B|  |
|  +------+       +------+  |
+---------------------------+
```

This diagram illustrates a logical architecture. The actual implementation and physical network topology depend on the vehicle's E/E architecture.

## 3. Major Components and Responsibilities

### 3.1 Diagnostic Tester

The Diagnostic Tester is the external diagnostic tool used by service equipment, development tools, or automated test systems.

Its main responsibilities include:

- Discovering available DoIP vehicles.
- Establishing IP-based communication with a vehicle.
- Performing routing activation when required.
- Sending diagnostic requests to target ECUs.
- Receiving diagnostic responses.
- Handling communication errors and connection states.

A tester typically contains several logical software layers:

| Layer | Responsibility |
|---|---|
| Diagnostic Application | Executes diagnostic procedures and test cases. |
| UDS Client | Creates and interprets UDS diagnostic messages. |
| DoIP Client | Handles DoIP headers, connection management, and diagnostic transport. |
| TCP/IP Stack | Provides IP-based communication services. |
| Ethernet Interface | Provides physical and data-link connectivity. |

The UDS client and DoIP client have different responsibilities. UDS defines diagnostic services, while DoIP provides the transport mechanism for carrying diagnostic messages over IP.

### 3.2 DoIP Entity

The DoIP Entity is the protocol-level communication endpoint within the vehicle.

It implements DoIP-specific functions and communicates with external diagnostic testers.

Its responsibilities may include:

- Processing DoIP messages.
- Responding to vehicle identification and discovery requests.
- Managing diagnostic communication connections.
- Processing routing activation requests.
- Handling diagnostic messages and associated acknowledgements.
- Reporting protocol-level errors.
- Forwarding diagnostic messages toward their intended destinations.

A DoIP entity may be implemented as part of a central gateway, a dedicated diagnostic gateway, or another vehicle networking component, depending on the vehicle architecture.

It is important to distinguish the logical DoIP Entity from the physical gateway. They may be implemented in the same device, but they represent different architectural concepts.

### 3.3 Diagnostic Gateway

The Diagnostic Gateway provides connectivity between different in-vehicle networks and enables diagnostic communication with ECUs located behind the gateway.

For example, a vehicle may contain:

- Ethernet-connected ECUs.
- CAN-connected ECUs.
- Other network segments.
- A central gateway connecting multiple domains.

When a diagnostic request is addressed to an ECU behind the gateway, the gateway is responsible for forwarding the request through the appropriate vehicle network.

The gateway may also perform network-specific adaptation and routing.

The exact gateway architecture and forwarding behavior are implementation-dependent.

### 3.4 Target ECU

The Target ECU is the electronic control unit that receives and processes the diagnostic request.

Its responsibilities typically include:

- Receiving diagnostic messages.
- Processing UDS services.
- Performing requested diagnostic operations.
- Generating diagnostic responses.
- Reporting negative responses when requests cannot be processed.

The target ECU does not necessarily need to implement the complete DoIP protocol. In a gateway-based architecture, the DoIP entity and gateway may handle the IP-based transport, while the target ECU communicates through another in-vehicle network.

## 4. DoIP Protocol Layers

DoIP operates on top of the TCP/IP and UDP/IP networking infrastructure.

A simplified protocol stack is shown below:

```text
+--------------------------------+
|       Diagnostic Application   |
+--------------------------------+
|               UDS              |
+--------------------------------+
|              DoIP              |
+--------------------------------+
|          TCP / UDP             |
+--------------------------------+
|               IP               |
+--------------------------------+
|            Ethernet            |
+--------------------------------+
```

The stack illustrates the relationship between diagnostic services and network transport. The exact protocol path depends on the message type.

### 4.1 UDS Layer

Unified Diagnostic Services (UDS), specified by the ISO 14229 series, defines diagnostic services such as:

- Diagnostic Session Control
- ECU Reset
- Read Data By Identifier
- Write Data By Identifier
- Security Access
- Routine Control
- Request Download
- Transfer Data
- Request Transfer Exit

UDS defines what diagnostic operation is requested.

It does not define the complete IP-based transport mechanism used by DoIP.

### 4.2 DoIP Layer

The DoIP layer provides the protocol mechanisms required to transport diagnostic messages over IP.

Its functions include:

- DoIP message framing.
- Payload type identification.
- Vehicle identification and discovery mechanisms.
- Routing activation.
- Diagnostic message transport.
- Diagnostic message acknowledgement and error handling.

A DoIP message contains a common header followed by a payload.

The header allows the receiver to identify the message type and determine how the payload should be processed.

### 4.3 Transport Layer: TCP and UDP

DoIP uses both UDP and TCP for different communication purposes.

| Transport | Typical DoIP Usage |
|---|---|
| UDP | Vehicle discovery and related identification communication. |
| TCP | Connection-oriented diagnostic communication and routing activation. |

UDP provides lightweight datagram communication and is suitable for vehicle discovery.

TCP provides reliable, connection-oriented communication and is used for diagnostic communication.

The use of TCP and UDP is not interchangeable: each serves a different role in the DoIP communication lifecycle.

### 4.4 Network and Data-Link Layers

IP provides addressing and packet delivery across the network.

Ethernet provides the underlying data-link connectivity in an Ethernet-based DoIP environment.

The vehicle network topology determines how diagnostic traffic reaches the DoIP entity and, ultimately, the target ECU.

## 5. Logical Communication Channels

From an architectural perspective, DoIP communication can be divided into two major phases.

### 5.1 Vehicle Discovery

Before establishing diagnostic communication, a tester needs to identify the target vehicle and obtain the information required to communicate with it.

This phase uses UDP-based communication.

Typical operations include:

- Vehicle identification requests.
- Vehicle identification responses.
- Vehicle announcements.

Discovery allows the tester to identify available DoIP entities without first establishing a diagnostic TCP connection.

### 5.2 Diagnostic Communication

After identifying the vehicle, the tester establishes a TCP connection to the DoIP entity.

The communication lifecycle includes:

1. TCP connection establishment.
2. Routing activation.
3. Diagnostic message exchange.
4. Diagnostic acknowledgements and error handling.
5. Connection termination.

Routing activation is an important DoIP mechanism. It establishes the diagnostic communication relationship between the tester and the DoIP entity.

It should not be confused with TCP connection establishment: a successful TCP connection alone does not mean that diagnostic routing has been activated.

## 6. Addressing and Routing Concepts

DoIP uses several addressing concepts to support diagnostic communication.

### 6.1 IP Address

The IP address identifies a network endpoint at the IP layer.

A tester uses the vehicle's IP address to communicate with the DoIP entity.

### 6.2 Logical Address

DoIP uses logical addresses to identify diagnostic communication participants.

For example:

- A tester has a source logical address.
- A target ECU has a logical address.
- The DoIP entity uses logical addressing information to process and route diagnostic communication.

Logical addresses are different from IP addresses.

An IP address identifies a network endpoint, while a logical address identifies a diagnostic communication participant within the DoIP environment.

### 6.3 Source and Target Addresses

Diagnostic messages contain source and target logical addressing information.

These addresses allow the DoIP entity to determine:

- Which tester sent the diagnostic request.
- Which ECU is the intended target.
- Where the corresponding response should be directed.

The actual routing behavior depends on the vehicle network architecture.

## 7. Important Architectural Distinctions

Several concepts are easy to confuse when first studying DoIP.

| Concept | Meaning |
|---|---|
| UDS | Defines diagnostic services and application-level diagnostic behavior. |
| DoIP | Defines diagnostic communication over IP, including message transport and routing mechanisms. |
| TCP | Provides reliable connection-oriented transport. |
| UDP | Provides datagram transport used for discovery-related communication. |
| IP Address | Identifies a network endpoint. |
| Logical Address | Identifies a diagnostic communication participant. |
| TCP Connection | Establishes a transport connection. |
| Routing Activation | Establishes the DoIP diagnostic routing relationship. |

Understanding these distinctions is essential when designing a DoIP stack or debugging diagnostic communication.

## 8. Engineering Considerations

When translating the architecture into software, the following design considerations are important.

### 8.1 Separation of Protocol Layers

Keep the following responsibilities logically separated:

- Ethernet/IP communication.
- TCP and UDP transport.
- DoIP message framing and parsing.
- DoIP connection and routing activation management.
- Diagnostic message forwarding.
- UDS service processing.

This separation improves maintainability, testability, and portability.

### 8.2 Message Parsing and Validation

A DoIP implementation should validate incoming messages before processing them.

Important checks include:

- Header structure.
- Protocol version and inverse version information.
- Payload type.
- Payload length.
- Message-specific payload structure.
- Addressing information.
- Message-specific validity conditions.

Malformed or unsupported messages should be handled according to the applicable protocol requirements.

### 8.3 Connection State Management

TCP connection state and DoIP routing activation state should be managed explicitly.

For example, an implementation should distinguish between:

- No TCP connection.
- TCP connection established.
- Routing activation requested.
- Routing activation accepted.
- Diagnostic communication active.
- Connection closed or failed.

The state machine should follow the applicable ISO 13400 requirements.

### 8.4 Error Handling

Error handling should distinguish between different layers:

- Network-level errors.
- TCP connection errors.
- DoIP protocol errors.
- Routing activation failures.
- Diagnostic message errors.
- UDS negative responses.

Keeping these error categories separate makes debugging much easier.

### 8.5 Security

A DoIP architecture should also consider secure communication and diagnostic access control.

TLS can protect the communication channel where supported and configured, but secure transport does not automatically grant permission to execute every diagnostic service.

Transport security and diagnostic authorization are separate concerns.

## 9. Summary

DoIP provides an IP-based transport mechanism for automotive diagnostic communication.

Its architecture connects external diagnostic testers with vehicle diagnostic entities and target ECUs through TCP/IP and UDP/IP networking.

The most important architectural concepts are:

- UDS defines diagnostic services.
- DoIP provides diagnostic communication over IP.
- UDP supports vehicle discovery.
- TCP supports connection-oriented diagnostic communication.
- Routing activation establishes the DoIP diagnostic routing relationship.
- Logical addresses identify diagnostic communication participants.
- Gateways enable communication across different in-vehicle network segments.

A clear understanding of these concepts provides the foundation for studying DoIP communication sequences, security mechanisms, and practical software implementation.

## 10. References

- ISO 13400-2:2019 — Road vehicles — Diagnostic communication over Internet Protocol (DoIP) — Part 2: Transport protocol and network layer services.
- ISO 14229 series — Road vehicles — Unified Diagnostic Services (UDS).
- ISO 13400 series — Road vehicles — Diagnostic communication over Internet Protocol (DoIP).

For normative protocol behavior, refer to the applicable official standards.