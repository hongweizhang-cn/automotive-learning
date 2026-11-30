# ISO 13400 Requirement Mapping

## 1. Introduction

Reading a communication protocol standard is only the first step toward implementing a compliant software system.

In an automotive development environment, protocol requirements must be translated into:

- Software architecture.
- Module responsibilities.
- Interface definitions.
- State management.
- Message validation.
- Error handling.
- Verification and test cases.

This process is commonly referred to as requirement analysis and requirement mapping.

For DoIP, ISO 13400-2 defines protocol behavior and network-layer services. An implementation must translate the applicable requirements into concrete software behavior and verification activities.

This document describes an engineering-oriented approach to mapping ISO 13400 requirements to software modules and test activities.

**Reference:** ISO 13400-2:2019.

**Important:** The tables in this document are engineering examples, not a reproduction of the official ISO requirement tables. Requirement IDs and clause references should be populated and verified against the official standard before being used in a real compliance or verification project.

## 2. From Standard Requirements to Software Implementation

A practical requirement-mapping process can be divided into six steps:

```text
+------------------------------+
| 1. Standard Requirement      |
|                              |
| Identify normative behavior  |
+--------------+---------------+
               |
               v
+------------------------------+
| 2. Requirement Analysis      |
|                              |
| Understand conditions,       |
| inputs, outputs, and errors  |
+--------------+---------------+
               |
               v
+------------------------------+
| 3. Software Architecture     |
|                              |
| Identify responsible modules |
+--------------+---------------+
               |
               v
+------------------------------+
| 4. Software Design           |
|                              |
| Define interfaces, states,   |
| and processing logic         |
+--------------+---------------+
               |
               v
+------------------------------+
| 5. Implementation            |
|                              |
| Develop and integrate code   |
+--------------+---------------+
               |
               v
+------------------------------+
| 6. Verification              |
|                              |
| Create and execute test cases|
+------------------------------+
```

Each requirement should be traceable from the original standard to its implementation and verification evidence.

## 3. Requirement Classification

Before assigning requirements to software modules, classify them according to their functional purpose.

A useful classification for DoIP is:

| Requirement Category | Typical Scope |
|---|---|
| Message Format | Header structure, payload types, payload length, field validation. |
| Vehicle Discovery | Identification requests, responses, announcements. |
| UDP Communication | Datagram processing, addressing, port behavior. |
| TCP Communication | Connection establishment, connection handling, termination. |
| Routing Activation | Activation request processing and response handling. |
| Diagnostic Communication | Diagnostic message transport and acknowledgements. |
| Error Handling | Invalid messages, unsupported payloads, negative acknowledgements. |
| Timing | Communication parameters, timeouts, and timing-related behavior. |
| Security | Applicable secure communication and security-related behavior. |
| Protocol Version | Supported protocol versions and version-related handling. |

This classification provides a useful starting point for defining software modules and verification responsibilities.

## 4. Software Architecture Mapping

A DoIP implementation can be divided into several logical modules.

| Software Module | Main Responsibility |
|---|---|
| DoIP Header Parser | Parses and validates common DoIP headers. |
| Payload Handler | Processes different DoIP payload types. |
| UDP Discovery Manager | Handles vehicle identification and announcement messages. |
| UDP Communication Manager | Manages UDP socket communication and datagrams. |
| TCP Connection Manager | Handles TCP connection establishment and termination. |
| Routing Activation Manager | Processes routing activation requests and responses. |
| Diagnostic Message Handler | Processes diagnostic messages and acknowledgements. |
| Diagnostic Router | Routes diagnostic communication to the appropriate destination. |
| Connection State Manager | Maintains communication states and associated resources. |
| Security Manager | Integrates applicable authentication and secure communication mechanisms. |
| Error Handler | Handles protocol-level errors and error reporting. |

These modules represent logical responsibilities. They may be combined or separated differently depending on the target software architecture.

### 4.1 Example Software Architecture

```text
+------------------------------------------------+
|              Diagnostic Application            |
+------------------------------------------------+
|                                                |
|              DoIP Application Layer            |
|                                                |
|  +---------------+   +----------------------+  |
|  | UDP Discovery |   | Routing Activation   |  |
|  | Manager       |   | Manager              |  |
|  +---------------+   +----------------------+  |
|                                                |
|  +---------------+   +----------------------+  |
|  | Diagnostic    |   | Connection State     |  |
|  | Message Handler|  | Manager              |  |
|  +---------------+   +----------------------+  |
|                                                |
+------------------------------------------------+
|                DoIP Protocol Core              |
|                                                |
|  +---------------+   +----------------------+  |
|  | Header Parser |   | Payload Handler      |  |
|  +---------------+   +----------------------+  |
|                                                |
|  +---------------+   +----------------------+  |
|  | Error Handler |   | Diagnostic Router    |  |
|  +---------------+   +----------------------+  |
|                                                |
+------------------------------------------------+
|               Transport Layer                  |
|                                                |
|  +---------------+   +----------------------+  |
|  | UDP Manager   |   | TCP Manager          |  |
|  +---------------+   +----------------------+  |
|                                                |
+------------------------------------------------+
|                Network Layer                   |
+------------------------------------------------+
|                Ethernet Driver                 |
+------------------------------------------------+
```

This architecture is an example of a modular implementation. It is not a mandatory ISO-defined software architecture.

## 5. Requirement-to-Module Mapping

The following table illustrates how protocol behavior can be translated into software responsibilities.

The requirement descriptions are intentionally written at a functional level. They must be replaced or supplemented with exact normative requirement references from the official standard.

| Requirement Area | Functional Requirement Example | Responsible Module |
|---|---|---|
| Header Processing | Validate the common DoIP header before payload processing. | DoIP Header Parser |
| Payload Processing | Identify the payload type and dispatch the message to the appropriate handler. | Payload Handler |
| Vehicle Identification | Process vehicle identification requests and generate the appropriate response. | UDP Discovery Manager |
| Vehicle Announcement | Generate and process vehicle announcement messages under the applicable conditions. | UDP Discovery Manager |
| UDP Port Handling | Configure and use the required UDP endpoints. | UDP Communication Manager |
| TCP Connection | Establish and manage TCP communication with a tester. | TCP Connection Manager |
| Routing Activation | Validate activation requests and generate the corresponding response. | Routing Activation Manager |
| Diagnostic Message | Process incoming diagnostic messages and their addressing information. | Diagnostic Message Handler |
| Diagnostic Routing | Forward diagnostic messages to the intended destination. | Diagnostic Router |
| Connection State | Maintain communication state and associated resources. | Connection State Manager |
| Protocol Errors | Detect and report invalid or unsupported messages. | Error Handler |
| Security | Apply the configured secure communication and authentication policy. | Security Manager |

A single standard requirement may involve multiple modules. Conversely, one software module may implement several requirements.

The mapping should therefore support many-to-many relationships rather than assuming a strict one-to-one relationship.

## 6. Requirement-to-Test Mapping

Requirements should not stop at software design.

Each requirement needs a verification method and corresponding test evidence.

Possible verification methods include:

- Unit Testing.
- Integration Testing.
- Protocol Conformance Testing.
- Network Testing.
- Negative Testing.
- Robustness Testing.
- Security Testing.

### 6.1 Example Verification Matrix

| Requirement Area | Test Scenario | Expected Result | Verification Level |
|---|---|---|---|
| Header Processing | Receive a valid DoIP header. | Header is parsed successfully. | Unit Test |
| Header Processing | Receive an invalid protocol version field. | Message is handled according to the applicable protocol rules. | Unit Test |
| Payload Processing | Receive a supported payload type. | Correct payload handler is invoked. | Unit Test |
| Vehicle Discovery | Send a valid identification request. | The expected discovery response is generated. | Integration Test |
| Vehicle Announcement | Receive a valid announcement. | Vehicle information is processed correctly. | Integration Test |
| UDP Handling | Receive a datagram with an unexpected source endpoint. | Message is processed or rejected according to applicable requirements. | Integration Test |
| TCP Connection | Establish a valid TCP connection. | Connection is accepted when the required conditions are met. | Integration Test |
| Routing Activation | Send a valid routing activation request. | Appropriate activation response is generated. | Protocol Test |
| Routing Activation | Send an invalid activation request. | Appropriate rejection behavior is observed. | Negative Test |
| Diagnostic Message | Send a valid diagnostic message. | The message is processed and routed correctly. | Integration Test |
| Diagnostic Message | Send a malformed diagnostic message. | Invalid message is handled according to protocol requirements. | Negative Test |
| Error Handling | Send an unsupported payload type. | Appropriate error handling is performed. | Negative Test |
| Connection Management | Close the TCP connection. | Associated communication resources are released correctly. | Integration Test |

The expected result should be refined using the exact requirement wording, applicable conditions, and response behavior specified by the standard.

## 7. Detailed Mapping Example: Routing Activation

Routing activation is a useful example because it involves message parsing, logical addressing, state management, and response generation.

### 7.1 Functional Analysis

A routing activation requirement can be decomposed into the following questions:

1. What message does the tester send?
2. Which fields must be validated?
3. What is the current communication state?
4. What conditions determine whether the request can be accepted?
5. What response should be generated?
6. How should the communication state change?
7. What should happen if the request is invalid or cannot be accepted?

### 7.2 Software Design Mapping

| Design Item | Description |
|---|---|
| Input | Routing Activation Request received through TCP. |
| Parser | Extract and validate the routing activation payload. |
| Address Validation | Check the relevant logical addressing information. |
| State Validation | Check whether activation is permitted in the current state. |
| Activation Processing | Apply the applicable activation conditions. |
| Response Generation | Generate the appropriate Routing Activation Response. |
| State Update | Update the connection and routing activation state when appropriate. |
| Error Handling | Handle invalid requests and rejected activation attempts. |

### 7.3 Example State Model

```text
+-----------------------+
| TCP Connection Closed |
+-----------+-----------+
            |
            | TCP Connected
            v
+-----------------------+
| TCP Connected         |
+-----------+-----------+
            |
            | Routing Activation Request
            v
+-----------------------+
| Activation Processing |
+-----------+-----------+
            |
       +----+----+
       |         |
   Accepted   Rejected
       |         |
       v         v
+------------+  +------------------+
| Activated  |  | Activation Failed|
+------------+  +------------------+
```

This is a simplified design model. The complete state behavior and allowed transitions must be derived from the applicable standard requirements.

### 7.4 Example Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| RA-001 | Valid routing activation request. | Activation succeeds when all required conditions are satisfied. |
| RA-002 | Invalid request structure. | Request is handled according to the applicable error rules. |
| RA-003 | Unsupported activation type. | Request is rejected or handled according to the applicable rules. |
| RA-004 | Activation request with invalid addressing information. | Request is handled according to the addressing requirements. |
| RA-005 | Repeated activation request. | Behavior follows the specified connection and activation rules. |
| RA-006 | Activation request after TCP connection loss. | Request is not processed as if a valid connection still existed. |

The final test specifications should include preconditions, input messages, expected response fields, state transitions, and postconditions.

## 8. Requirement Traceability Matrix (RTM)

A Requirement Traceability Matrix (RTM) provides a structured relationship between the original standard, software implementation, and verification evidence.

A practical RTM can contain the following fields:

| Field | Description |
|---|---|
| Requirement ID | Unique identifier for the requirement. |
| Standard Reference | ISO standard clause or requirement reference. |
| Requirement Description | Summary of the normative behavior. |
| Requirement Type | Functional, interface, timing, security, or other classification. |
| Software Module | Module responsible for implementation. |
| Design Reference | Relevant architecture or software design section. |
| Test Case ID | Verification test case identifier. |
| Verification Method | Unit, integration, protocol, security, or other test method. |
| Test Result | Pass, Fail, Not Tested, or Not Applicable. |
| Evidence | Test report, log, trace, or other verification artifact. |

### 8.1 Example RTM Structure

The following entries are illustrative placeholders. They are not actual ISO requirement IDs or clause references.

| Requirement ID | Standard Reference | Requirement Description | Software Module | Test Case |
|---|---|---|---|---|
| REQ-DOIP-001 | To be verified | Validate the common DoIP header. | Header Parser | TC-DOIP-001 |
| REQ-DOIP-002 | To be verified | Process vehicle identification requests. | UDP Discovery Manager | TC-DOIP-002 |
| REQ-DOIP-003 | To be verified | Handle TCP connection establishment. | TCP Connection Manager | TC-DOIP-003 |
| REQ-DOIP-004 | To be verified | Process routing activation requests. | Routing Activation Manager | TC-DOIP-004 |
| REQ-DOIP-005 | To be verified | Handle diagnostic message transport. | Diagnostic Message Handler | TC-DOIP-005 |
| REQ-DOIP-006 | To be verified | Handle invalid or unsupported messages. | Error Handler | TC-DOIP-006 |

For a real development project, each entry should be linked to an exact standard reference and a test case with measurable expected results.

## 9. Important Requirement Analysis Considerations

### 9.1 Mandatory and Optional Requirements

Not every feature is necessarily mandatory for every implementation.

During requirement analysis, distinguish between:

- Mandatory requirements.
- Conditional requirements.
- Optional capabilities.
- Implementation-dependent behavior.
- Requirements that apply only to specific configurations.

Do not assume that a feature is mandatory simply because it appears in the standard.

### 9.2 Positive and Negative Behavior

A complete implementation must consider both valid and invalid inputs.

For each major message type, analyze:

- Valid message.
- Invalid header.
- Invalid payload length.
- Unsupported payload type.
- Invalid addressing information.
- Unexpected message sequence.
- Message received in an invalid communication state.

Negative behavior is often as important as the normal communication path.

### 9.3 Timing Requirements

Timing requirements should be mapped separately from basic functional requirements.

For each timing-related requirement, identify:

- Triggering event.
- Start and end points of the measurement.
- Required timing parameter.
- Applicable communication state.
- Timeout behavior.
- Recovery or error handling behavior.

Avoid implementing timing behavior based only on assumptions from a successful test trace.

### 9.4 Protocol Version Management

Protocol version behavior should be explicitly considered.

A DoIP implementation should define:

- Supported protocol versions.
- How incoming version information is validated.
- How unsupported versions are handled.
- Whether different communication functions have version-specific behavior.

The implementation should be verified against the applicable version requirements rather than relying on hardcoded assumptions.

### 9.5 Security Requirements

Security-related requirements should be mapped across multiple software layers.

For example, secure transport, certificate validation, tester authentication, and diagnostic authorization may involve different components.

Do not map all security requirements to a single TLS module.

## 10. Practical Workflow for an Embedded Software Engineer

When implementing a protocol such as DoIP, a practical workflow is:

**Step 1 — Read and classify requirements**

Extract relevant requirements from the standard and classify them by function.

**Step 2 — Identify interfaces and dependencies**

Determine which requirements depend on UDP, TCP, logical addressing, diagnostic routing, or other system components.

**Step 3 — Define software modules**

Assign implementation responsibilities to clearly defined software modules.

**Step 4 — Design state machines**

Identify the states, events, conditions, and transitions required by the protocol.

**Step 5 — Define message processing**

Specify parsing, validation, response generation, and error handling.

**Step 6 — Create verification cases**

Translate each requirement into one or more test scenarios.

**Step 7 — Establish traceability**

Connect the standard requirement, software design, implementation, and test evidence.

**Step 8 — Review coverage**

Check that:

- Every applicable requirement has an implementation responsibility.
- Every applicable requirement has a verification method.
- Every implemented feature can be traced back to its requirement.
- Every test result has corresponding evidence.
- Conditional and optional requirements are handled correctly.

## 11. Applying This Approach to the Mini DoIP Gateway Project

The requirement-mapping approach can also be applied to a personal C99-based DoIP learning project.

The objective is not to claim full ISO 13400 compliance, but to demonstrate how protocol knowledge can be translated into practical software engineering.

A possible implementation mapping is:

| Learning Area | Potential Implementation Component | Verification Approach |
|---|---|---|
| Common Header | Header encoder and decoder | Unit tests for valid and invalid headers. |
| Payload Types | Payload type definitions and dispatch | Verify payload classification. |
| UDP Discovery | UDP discovery module | Send and receive discovery messages. |
| TCP Communication | TCP connection manager | Test connection establishment and termination. |
| Routing Activation | Routing activation handler | Verify request validation and response handling. |
| Diagnostic Messages | Diagnostic message handler | Test message framing and addressing. |
| Error Handling | Protocol error handling module | Test malformed and unsupported messages. |
| Connection State | Connection state manager | Verify state transitions and cleanup. |

The project can use a staged implementation strategy:

1. Implement and test common DoIP header processing.
2. Implement payload type definitions and validation.
3. Implement UDP vehicle discovery.
4. Implement TCP connection management.
5. Implement routing activation.
6. Implement diagnostic message handling.
7. Add error handling and state management.
8. Expand verification coverage.

Each stage should have corresponding unit tests and integration tests.

The project should clearly distinguish implemented features from planned features and should not claim complete ISO compliance without a comprehensive conformance assessment.

## 12. Key Takeaways

Requirement mapping is the bridge between protocol knowledge and engineering implementation.

For DoIP, a good requirement-mapping process should:

- Start from the normative requirements in ISO 13400.
- Classify requirements by functional area.
- Map requirements to software modules.
- Define message handling and state behavior.
- Translate requirements into test cases.
- Maintain traceability from the standard to verification evidence.
- Distinguish mandatory requirements from optional or conditional behavior.

This approach is applicable not only to DoIP, but also to other automotive communication protocols and embedded software projects.

## 13. References

- ISO 13400-2:2019 — Road vehicles — Diagnostic communication over Internet Protocol (DoIP) — Part 2: Transport protocol and network layer services.
- ISO 14229 series — Road vehicles — Unified Diagnostic Services (UDS).
- ISO/IEC/IEEE 29148 — Systems and software engineering — Life cycle processes — Requirements engineering.

For actual compliance analysis, use the official standard text and maintain exact requirement references and verification evidence.