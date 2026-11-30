
# Automotive Diagnostics

This directory contains technical learning notes related to automotive diagnostic technologies, communication protocols, and diagnostic system architectures.

The primary focus is on understanding how diagnostic systems work in modern vehicles, how diagnostic communication is implemented over different transport networks, and how protocol requirements can be translated into software design and implementation.

## Topics

### DoIP — Diagnostics over Internet Protocol

DoIP enables diagnostic communication between external test equipment and vehicle electronic control units (ECUs) over IP-based networks.

The following documents cover the main technical aspects of DoIP, based on the ISO 13400 series, with particular focus on ISO 13400-2:2019.

| Document | Description |
|---|---|
| [DoIP Protocol Architecture](ISO13400/doip-protocol-architecture.md) | Explains the overall DoIP architecture, major components, protocol layers, and responsibilities. |
| [DoIP Communication Sequence](ISO13400/doip-communication-sequence.md) | Describes the typical communication lifecycle, from vehicle discovery and connection establishment to diagnostic message exchange. |
| [DoIP Security and TLS](ISO13400/doip-security-and-tls.md) | Explores secure communication, TLS, certificates, authentication, and the distinction between transport security and diagnostic authorization. |
| [UDP Discovery and Port Management](ISO13400/udp-discovery-and-port-management.md) | Examines UDP-based vehicle discovery, announcement mechanisms, and port management considerations. |
| [ISO 13400 Requirement Mapping](ISO13400/iso13400-requirement-mapping.md) | Provides an engineering-oriented approach to mapping protocol requirements to software modules, interfaces, and verification activities. |

## Learning Objectives

The objectives of this learning section are to:

- Understand the architecture and operating principles of automotive diagnostic communication over IP.
- Understand the roles of diagnostic testers, DoIP entities, gateways, and vehicle ECUs.
- Analyze the communication lifecycle and the responsibilities of UDP and TCP.
- Understand routing activation and diagnostic message forwarding.
- Explore security mechanisms and their relationship with diagnostic access control.
- Translate protocol-level requirements into software architecture and implementation tasks.

## Related Standards

The main reference for this topic is:

- **ISO 13400-2:2019** — Road vehicles — Diagnostic communication over Internet Protocol (DoIP) — Part 2: Transport protocol and network layer services.

Other related standards and technologies may include:

- ISO 13400 series — Diagnostic communication over Internet Protocol.
- ISO 14229 series — Unified Diagnostic Services (UDS).
- ISO 15765 series — Diagnostic communication over CAN.
- TCP/IP networking protocols.
- TLS — Transport Layer Security.

## Related Implementation Project

The knowledge documented here is complemented by a practical C99-based learning project:

- [Mini DoIP Gateway](https://github.com/hongweizhang-cn/mini-doip-gateway)

The implementation project is intended to validate protocol understanding through software design, coding, and testing. It is a personal learning project and should not be considered a fully ISO 13400-compliant implementation.

## Documentation Approach

These documents are independent technical learning notes based on standards study and engineering analysis.

They focus on:

- Explaining protocol concepts in an engineering context.
- Describing component responsibilities and communication relationships.
- Connecting protocol behavior with software architecture.
- Identifying implementation considerations and verification points.

They are not substitutes for the original ISO standards. For normative requirements, message formats, parameter values, and timing constraints, always refer to the applicable official standard edition.