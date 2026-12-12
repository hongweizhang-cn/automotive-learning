# Lesson 2: Ethernet Switch Architecture

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Explain the basic architecture and operation of an Ethernet switch.
- Understand the roles of ingress ports, egress ports, switching fabric, and MAC address tables.
- Explain how an Ethernet switch learns MAC addresses.
- Understand how unicast, broadcast, and multicast Ethernet frames are forwarded.
- Distinguish between known unicast, unknown unicast, and broadcast forwarding.
- Understand the differences between Store-and-Forward and Cut-Through switching.
- Identify common Ethernet switch configuration and management functions.
- Understand important engineering considerations when selecting and integrating Ethernet switches in automotive networks.

## 2. Prerequisites

Before starting this lesson, you should understand:

- Basic Ethernet frame structure.
- MAC addresses.
- Layer 2 switching.
- Star and cascaded switch topologies.
- Physical connectivity and logical connectivity.
- The basic role of Ethernet switches in Zonal Architecture.

Recommended review:

- Lesson 1: Automotive Ethernet Network Topology.

## 3. Ethernet Switch Fundamentals

### 3.1 What Is an Ethernet Switch?

An Ethernet switch is a network device primarily operating at Layer 2 of the OSI model.

Its main responsibility is to receive Ethernet frames and forward them to the appropriate output ports based on destination MAC addresses.

Unlike a traditional shared Ethernet hub, a switch can independently forward frames between different ports.

For example:

```text
              +-------------------+
              |   Ethernet Switch |
              |                   |
              |   MAC Table       |
              |   Switching       |
              |   Fabric          |
              +---+----+----+-----+
                  |    |    |
                  |    |    |
                ECU1  ECU2  ECU3
```

When ECU1 sends an Ethernet frame to ECU2, the switch determines which output port is associated with ECU2's destination MAC address.

If the destination is known, the switch forwards the frame through the corresponding port instead of broadcasting it to every connected device.

### 3.2 Ethernet Switch vs. Ethernet Hub

An Ethernet hub is a Layer 1 device that repeats incoming electrical or optical signals to its other ports.

It does not inspect MAC addresses or make forwarding decisions.

An Ethernet switch operates at Layer 2 and makes forwarding decisions based on Ethernet frame information.

| Feature | Ethernet Hub | Ethernet Switch |
|---|---|---|
| OSI Layer | Layer 1 | Primarily Layer 2 |
| MAC Address Learning | No | Yes |
| Frame Forwarding | Repeats signals to other ports | Selectively forwards frames |
| Collision Domain | Shared | Normally one per half-duplex segment |
| Bandwidth Usage | Shared | Port-based forwarding capacity |
| Typical Automotive Use | Not typical in modern switched networks | Common in Automotive Ethernet networks |

Modern full-duplex switched Ethernet networks do not use traditional Ethernet collision detection (CSMA/CD).

### 3.3 Why Are Ethernet Switches Important in Automotive Networks?

Automotive Ethernet switches provide the communication infrastructure connecting different ECUs and computing platforms.

Typical applications include:

- Connecting Zonal Controllers to the Central Computing Platform.
- Connecting cameras and radar sensors to ADAS processing systems.
- Connecting IVI systems to other vehicle network nodes.
- Connecting gateways and Ethernet-based ECUs.
- Aggregating multiple Ethernet connections into a vehicle backbone.

In a Zonal Architecture, an Ethernet switch may be integrated into a Zonal Controller to aggregate local Ethernet connections.

The switch provides frame forwarding, while the Zonal Controller may also provide additional processing, I/O management, and gateway functionality depending on its implementation.

## 4. Internal Architecture of an Ethernet Switch

### 4.1 Basic Switch Architecture

A typical Ethernet switch contains several important functional blocks:

- Physical Ports.
- MAC Layer Interfaces.
- Ingress Processing.
- Forwarding Database (FDB).
- Switching Fabric.
- Egress Processing.
- Buffer Management.
- Management and Control Interfaces.

A simplified architecture is shown below:

```text
                 Ethernet Switch
+------------------------------------------------+
|                                                |
|  Port 1              Port 2             Port 3 |
|    |                   |                  |    |
|    v                   v                  v    |
|  +------+           +------+           +------+ |
|  |Ingress|           |Ingress|           |Ingress|
|  |Process|           |Process|           |Process|
|  +------+           +------+           +------+ |
|     |                  |                  |     |
|     +------------------+------------------+     |
|                        |                        |
|                        v                        |
|              +-------------------+              |
|              | Forwarding Database|              |
|              |    MAC Address     |              |
|              |       Table        |              |
|              +-------------------+              |
|                        |                        |
|                        v                        |
|              +-------------------+              |
|              |  Switching Fabric |              |
|              +-------------------+              |
|                        |                        |
|          +-------------+-------------+          |
|          |             |             |          |
|          v             v             v          |
|      +------+      +------+      +------+        |
|      |Egress|      |Egress|      |Egress|        |
|      |Process|     |Process|     |Process|       |
|      +------+      +------+      +------+        |
|          |             |             |          |
+------------------------------------------------+
```

This is a conceptual architecture. Actual switch implementations may combine or distribute these functions differently.

### 4.2 Physical Ethernet Ports

An Ethernet switch port is a physical network interface used to connect an Ethernet device or another switch.

For example:

- Port 1: Front Camera ECU.
- Port 2: Front Radar ECU.
- Port 3: Central Computing Platform.
- Port 4: Diagnostic Gateway.

A physical Ethernet switch port is different from a TCP/UDP port.

| Term | OSI Layer | Meaning |
|---|---|---|
| Ethernet Switch Port | Layer 1/Layer 2 interface | Physical network connection |
| TCP/UDP Port | Layer 4 | Logical application/service identifier |

A switch port may have configurable parameters such as:

- Port Enable/Disable.
- Port Speed.
- Duplex Mode.
- VLAN Membership.
- Traffic Priority.
- Port Mirroring.
- Link Status Monitoring.

The available functions depend on the switch hardware and software.

### 4.3 Ingress Processing

Ingress refers to the incoming side of a switch port.

When an Ethernet frame arrives at a switch port, the switch performs ingress processing.

Typical operations include:

1. Receiving the Ethernet frame.
2. Checking frame validity, including supported error checks.
3. Identifying the source and destination MAC addresses.
4. Applying relevant ingress port and VLAN configuration.
5. Learning the source MAC address when applicable.
6. Determining the forwarding destination.

The exact processing sequence depends on the switch implementation.

### 4.4 Forwarding Database (FDB)

The Forwarding Database (FDB) is commonly used by an Ethernet switch to store learned MAC address information.

A simplified MAC address table may look like this:

| VLAN ID | MAC Address | Port |
|---|---|---|
| 10 | AA:AA:AA:AA:AA:01 | Port 1 |
| 10 | BB:BB:BB:BB:BB:02 | Port 2 |
| 20 | CC:CC:CC:CC:CC:03 | Port 3 |
| 20 | DD:DD:DD:DD:DD:04 | Port 4 |

The switch uses this information to determine where frames should be forwarded.

An FDB entry commonly contains:

- VLAN identifier or equivalent forwarding context.
- MAC address.
- Associated output port or forwarding destination.
- Entry type, such as dynamic or static.
- Aging or other implementation-specific information.

The MAC address table is not necessarily a static configuration.

In most conventional Ethernet switches, dynamically learned entries are created and updated automatically.

### 4.5 Switching Fabric

The switching fabric is the internal mechanism that transfers frames from ingress processing to the appropriate egress processing path.

It connects the switch's input and output functions.

Different switch architectures may use different internal implementations, including:

- Shared Memory.
- Shared Bus.
- Crossbar Switching.

The switching fabric must support the required forwarding capacity and traffic patterns.

For example, if multiple input ports simultaneously send traffic to different output ports, the switching fabric must handle these transfers within its available capacity.

### 4.6 Egress Processing

Egress refers to the outgoing side of a switch port.

Before a frame is transmitted through an output port, the switch may perform operations such as:

- Queue selection.
- Traffic scheduling.
- Priority handling.
- Frame filtering.
- VLAN tag handling.
- Output rate control.

If the output port is busy, frames may need to wait in an egress queue.

This is one reason why traffic congestion and buffer management are important in automotive network design.

## 5. MAC Address Learning and Frame Forwarding

### 5.1 MAC Address Learning

An Ethernet switch learns MAC addresses by examining the source MAC address of incoming frames.

For example:

```text
ECU1                         Ethernet Switch
 |                                  |
 |---- Frame --------------------->|
 |     Source MAC: MAC_A           |
 |     Destination MAC: MAC_B      |
 |                                  |
 |                           Learn MAC_A
 |                           on Port 1
 |                                  |
```

When the switch receives a frame from ECU1 through Port 1, it records that the source MAC address MAC_A is reachable through Port 1.

A simplified FDB entry becomes:

```text
MAC_A -> Port 1
```

The switch repeats this process as it receives frames from other devices.

MAC address learning allows the switch to build a forwarding database without requiring every device-to-port relationship to be manually configured.

### 5.2 Dynamic MAC Address Learning

Most conventional Ethernet switches support dynamic MAC address learning.

A typical learning process is:

1. A frame arrives at an ingress port.
2. The switch reads the source MAC address.
3. The switch associates the source MAC address with the ingress port and relevant VLAN context.
4. The FDB is updated.
5. The learned entry can be used for future forwarding decisions.

If a device moves to another port, the switch may update its forwarding information after receiving a frame with the same source MAC address on the new port.

The exact behavior depends on the switch configuration and implementation.

### 5.3 MAC Address Aging

Dynamically learned MAC address entries are generally not stored forever.

If a MAC address has not been observed for a configured aging period, its dynamic entry may be removed from the FDB.

This process is called MAC Address Aging.

Why is aging necessary?

Consider a device that is disconnected from Port 1 and later connected to Port 3.

If the switch retained the old MAC address entry indefinitely, it could continue forwarding frames toward the wrong port.

MAC aging helps prevent stale forwarding information.

Aging time is configurable on many managed switches, but the supported range and behavior vary by implementation.

### 5.4 Known Unicast Forwarding

A unicast Ethernet frame is intended for one destination MAC address.

If the destination MAC address is already present in the FDB, the switch performs known unicast forwarding.

Example:

```text
ECU1                 Switch                 ECU2
 |                     |                     |
 |---- Frame --------->|                     |
 |  Src: MAC_A         |                     |
 |  Dst: MAC_B         |                     |
 |                     |---- Frame --------->|
 |                     |                     |
```

Assume the MAC address table contains:

```text
MAC_A -> Port 1
MAC_B -> Port 2
```

The switch forwards the frame from Port 1 to Port 2.

It does not normally send the frame to every other port in the same VLAN.

### 5.5 Unknown Unicast Flooding

What happens if the destination MAC address is not found in the FDB?

The switch may perform unknown unicast flooding.

This means the switch forwards the frame through eligible ports in the same VLAN, except the ingress port, subject to port configuration and filtering rules.

Example:

```text
                       Ethernet Switch
                      /       |       \
                     /        |        \
                  ECU1       ECU2      ECU3
                   |
              Sends Frame
              Destination:
                MAC_X
```

If MAC_X is unknown, the switch may forward the frame to ECU2 and ECU3.

If the destination device responds, the switch can learn its source MAC address and associated port.

After learning, subsequent frames may use known unicast forwarding.

Unknown unicast flooding is different from broadcasting.

The destination MAC address in an unknown unicast frame is still a unicast address. The switch floods it because it does not know the destination port.

### 5.6 Broadcast Forwarding

A broadcast Ethernet frame uses the destination MAC address:

```text
FF:FF:FF:FF:FF:FF
```

A switch normally forwards broadcast frames to all eligible ports within the same VLAN, except the ingress port.

For example:

```text
                       Ethernet Switch
                      /       |       \
                     /        |        \
                  ECU1       ECU2      ECU3
                   |
               Broadcast
                 Frame
```

ECU2 and ECU3 receive the broadcast frame if their ports are eligible members of the same VLAN.

Broadcast traffic is an important consideration because excessive broadcasts can consume network resources.

### 5.7 Multicast Forwarding

A multicast Ethernet frame is intended for a group of receivers.

Unlike broadcast traffic, multicast traffic is not necessarily intended for every device in a VLAN.

Depending on switch capabilities and configuration, multicast forwarding can be handled through:

- Basic multicast flooding within the relevant forwarding domain.
- Static multicast forwarding entries.
- IGMP snooping for IPv4 multicast.
- MLD snooping for IPv6 multicast.

IGMP and MLD snooping allow a switch to learn which ports have requested specific multicast groups.

The switch can then forward multicast traffic only to relevant ports instead of flooding it to all ports.

Multicast forwarding can be important for automotive applications that distribute common data streams to multiple receivers.

For example, multiple vehicle applications may subscribe to the same sensor or service-related data stream.

The actual multicast communication architecture depends on the higher-layer protocols and OEM design.

### 5.8 Comparison of Frame Forwarding Types

| Frame Type | Destination MAC | Typical Forwarding Behavior |
|---|---|---|
| Known Unicast | Individual MAC address found in FDB | Forward to the associated port |
| Unknown Unicast | Individual MAC address not found in FDB | Flood within the eligible VLAN ports |
| Broadcast | FF:FF:FF:FF:FF:FF | Flood within the eligible VLAN ports |
| Multicast | Group MAC address | Forward according to multicast forwarding information or flood when appropriate |

## 6. Switching Methods

Ethernet switches may use different methods to forward frames.

Two commonly discussed methods are Store-and-Forward and Cut-Through switching.

### 6.1 Store-and-Forward Switching

In Store-and-Forward switching, the switch receives the complete Ethernet frame before forwarding it.

A simplified process:

1. Receive the complete frame.
2. Store the frame in a buffer.
3. Check the frame's validity, including the Frame Check Sequence (FCS).
4. Perform forwarding processing.
5. Transmit the frame through the selected egress port.

Conceptual flow:

```text
Ingress Port
     |
     v
Receive Complete Frame
     |
     v
Store in Buffer
     |
     v
Check Frame Validity
     |
     v
Forwarding Decision
     |
     v
Egress Port
```

Advantages:

- Can detect corrupted frames before forwarding them.
- Provides a clear buffering and forwarding model.
- Supports different ingress and egress speeds, subject to buffering and scheduling capabilities.

Disadvantages:

- Requires the complete frame to be received before transmission begins.
- Introduces additional forwarding latency.

### 6.2 Cut-Through Switching

In Cut-Through switching, the switch may begin forwarding a frame before receiving the entire frame.

After receiving enough information to determine the forwarding destination, it can start transmitting the frame through the selected egress port.

Conceptual flow:

```text
Ingress Port
     |
     v
Receive Initial Frame Bytes
     |
     v
Read Destination MAC
     |
     v
Determine Egress Port
     |
     v
Begin Forwarding
     |
     v
Continue Receiving Remaining Bytes
```

Advantages:

- Can reduce forwarding latency.
- May be useful for latency-sensitive communication.

Disadvantages:

- The switch may begin transmitting before the complete frame's FCS has been checked.
- Corrupted frames may already have started being forwarded.
- Implementation and buffering behavior can be more complex.

Some implementations support variations such as Fragment-Free switching.

### 6.3 Store-and-Forward vs. Cut-Through

| Feature | Store-and-Forward | Cut-Through |
|---|---|---|
| Complete Frame Reception | Required before forwarding | Not always required |
| Forwarding Latency | Generally higher | Potentially lower |
| FCS Validation Before Forwarding | Yes | Not necessarily |
| Buffering Requirement | Stores the complete frame | Depends on implementation |
| Error Handling | Can discard invalid frames before forwarding | May forward part of an invalid frame |
| Engineering Consideration | Integrity and buffering | Latency and error handling |

Important:

The actual forwarding latency depends on frame size, link speed, switch architecture, processing pipeline, and traffic conditions.

Cut-Through switching does not automatically guarantee deterministic end-to-end latency.

Similarly, Store-and-Forward switching does not automatically mean that a network cannot satisfy real-time requirements.

## 7. Managed Ethernet Switches

### 7.1 What Is a Managed Switch?

A managed Ethernet switch provides configuration, monitoring, and control capabilities beyond basic frame forwarding.

Typical management functions include:

- VLAN Configuration.
- Port Configuration.
- MAC Address Table Monitoring.
- Port Mirroring.
- Traffic Statistics.
- QoS Configuration.
- Multicast Management.
- Fault Monitoring.
- Management Access Control.

The exact functions depend on the switch model and software.

In automotive applications, managed switches are often used when the vehicle network requires more sophisticated traffic management, segmentation, diagnostics, or fault monitoring.

### 7.2 VLAN Configuration

A managed switch can assign ports to different VLANs.

For example:

```text
                    Ethernet Switch
                  +-------------------+
                  |                   |
                  |    VLAN 10        |
                  |    ADAS Network   |
                  |                   |
                  |    VLAN 20        |
                  |    Diagnostics    |
                  |                   |
                  +-------------------+
                      |           |
                   Port 1       Port 2
                      |           |
                   Camera     Diagnostic
                     ECU       Gateway
```

A VLAN allows a shared physical Ethernet infrastructure to support multiple logical Layer 2 networks.

VLANs will be covered in detail in Lesson 3.

### 7.3 Port Mirroring

Port Mirroring allows the switch to copy traffic from one or more selected ports to a monitoring port.

This is useful for network analysis using tools such as Wireshark.

Example:

```text
Camera ECU
    |
    |
 Port 1
    |
+---+------------------+
|   Ethernet Switch    |
|                      |
| Port 2 ---- Radar ECU|
|                      |
| Port 3 ---- DoIP ECU |
|                      |
| Port 4 ---- PC       |
|          (Monitor)   |
+----------------------+
```

If Port 1 is mirrored to Port 4, traffic received or transmitted through Port 1 can be copied to the monitoring PC, depending on the mirroring configuration.

Port Mirroring is commonly useful for:

- Capturing Ethernet frames.
- Analyzing communication problems.
- Investigating unexpected network traffic.
- Observing protocol behavior.
- Supporting cybersecurity analysis.

Important considerations:

- Mirrored traffic may exceed the monitoring port's available bandwidth.
- Some packets may be dropped if the monitoring port becomes congested.
- Port Mirroring does not guarantee that every frame on the network will be captured.

### 7.4 QoS and Traffic Prioritization

Quality of Service (QoS) provides mechanisms to classify and manage traffic according to configured priorities.

For example:

| Traffic Type | Example Priority Consideration |
|---|---|
| Critical Control Traffic | High priority |
| Time-Sensitive Sensor Data | High priority, depending on requirements |
| Diagnostic Communication | Application-dependent priority |
| OTA Package Download | May be rate-limited |
| Infotainment Traffic | Managed according to available resources |

A switch may use mechanisms such as priority queues and traffic scheduling to manage outgoing traffic.

IEEE 802.1Q defines VLAN tagging and Priority Code Point (PCP) fields that can be used for traffic classification.

However, assigning a high priority does not by itself guarantee an end-to-end latency bound.

The complete network must be designed and configured to meet its timing requirements.

QoS and TSN mechanisms will be explored further in Lesson 7.

## 8. Automotive Ethernet Switch Engineering Considerations

Automotive Ethernet switches have requirements beyond basic office or enterprise Ethernet switching.

### 8.1 Port Count and Bandwidth

The switch must provide enough ports and forwarding capacity for the connected devices.

For example:

A Front Zonal Controller may connect:

- Two Cameras.
- Two Radar Sensors.
- One Central Computing Platform uplink.
- One Diagnostic Gateway.

The switch must support the required port speeds and aggregate traffic.

Consider:

- 100BASE-T1.
- 1000BASE-T1.
- Higher-speed Automotive Ethernet technologies where required.
- Oversubscription between ingress traffic and egress capacity.
- Maximum traffic under normal and peak operating conditions.

A port supporting 1 Gbps does not mean the entire switch can forward 1 Gbps on every port simultaneously.

The switch's internal architecture and forwarding capacity must also be considered.

### 8.2 Latency

Switching latency is important for applications with strict timing requirements.

Factors affecting latency include:

- Switching method.
- Frame size.
- Link speed.
- Internal processing time.
- Queueing delay.
- Traffic congestion.
- QoS and scheduling configuration.

For real-time communication, average latency alone is not sufficient.

Worst-case latency and jitter may also need to be analyzed.

### 8.3 Buffer Management and Congestion

When multiple ingress ports send frames toward the same egress port, the switch may experience congestion.

Example:

```text
Camera 1 ----\
              \
Camera 2 ------> Ethernet Switch ----> Central Computing Unit
              /
Radar --------/
```

If the combined incoming traffic temporarily exceeds the available egress capacity, frames may need to wait in buffers.

If the buffers become full, frames may be dropped.

Important considerations include:

- Buffer capacity.
- Queue allocation.
- Traffic scheduling.
- Priority handling.
- Congestion monitoring.
- Frame drop behavior.

### 8.4 Reliability and Fault Handling

An Ethernet switch may become a critical component in a Zonal Architecture.

A switch failure could disconnect multiple ECUs and sensors.

Important design considerations include:

- Power supply stability.
- Thermal management.
- Hardware reliability.
- Link monitoring.
- Port failure detection.
- Switch reset and recovery behavior.
- Redundant network paths where required.
- Fault containment.

The impact of a switch failure depends on the vehicle network topology and the functions connected through that switch.

### 8.5 Automotive Environmental Requirements

Automotive switches must operate under demanding vehicle environmental conditions.

Typical engineering considerations include:

- Operating temperature range.
- Vibration and mechanical stress.
- Electromagnetic compatibility (EMC).
- Power supply variation.
- Transient voltage conditions.
- Long-term reliability.

The required environmental and electrical qualification depends on the vehicle program and component specifications.

### 8.6 Cybersecurity

An Ethernet switch is an important part of the vehicle's network infrastructure.

Depending on its capabilities, it may support security-related functions such as:

- VLAN-based network segmentation.
- Port access restrictions.
- Traffic filtering.
- Management interface protection.
- Secure configuration and firmware management.
- Monitoring and event reporting.

However, a standard Layer 2 switch does not automatically provide complete cybersecurity protection.

A vehicle network requires a broader cybersecurity architecture involving gateways, ECUs, communication protocols, access control, secure software, and security monitoring.

## 9. Practical Exercises

### Exercise 1: MAC Address Learning

Assume an Ethernet switch connects three ECUs:

- ECU A on Port 1.
- ECU B on Port 2.
- ECU C on Port 3.

Their MAC addresses are:

- ECU A: MAC_A.
- ECU B: MAC_B.
- ECU C: MAC_C.

Initially, the switch's MAC address table is empty.

ECU A sends an Ethernet frame to ECU B.

Questions:

1. What MAC address will the switch learn from this frame?

**Original Answer**
> MAC_A

**AI Answer**
> The switch will learn MAC_A from the Source MAC Address field of the received Ethernet frame.

2. Which port will the switch associate with MAC_A?

**Original Answer**
> Port 1

**AI Answer**
> The switch will associate MAC_A with Port 1.

3. Does the switch already know the output port for MAC_B?

**Original Answer**
> No

**AI Answer**
> No. The MAC address table is initially empty, and MAC_B has not yet been learned.

4. What forwarding behavior will the switch use?

**Original Answer**
> Unknown Unicast Flooding

**AI Answer**
> The switch will use Unknown Unicast Flooding. It will forward the frame to all eligible ports in the same VLAN except the ingress port (Port 1).

5. What happens when ECU B sends a response frame to ECU A?

**Original Answer**
> The switch will learn MAC_B and Port 2 from this frame and forward the frame to ECU_A by the combination of MAC_A and Port 1 learnt before.

**AI Answer**
> When the switch receives the response frame from ECU B on Port 2, it learns the mapping MAC_B → Port 2 from the Source MAC Address.

> Since MAC_A → Port 1 has already been learned, the switch can forward the response frame directly to Port 1 using its MAC address table.

> Unknown Unicast Flooding is no longer necessary for this communication.

### Exercise 2: Known Unicast vs. Unknown Unicast vs. Broadcast

Assume a switch connects four ECUs through four ports.

The MAC address table contains:

```text
MAC_A -> Port 1
MAC_B -> Port 2
MAC_C -> Port 3
```

Port 4 is connected to ECU D, but its MAC address has not yet been learned.

Questions:

1. What happens when ECU A sends a frame to MAC_B?

**Original Answer**
> The switch gets ECU A frame from Port 1 and forward it to ECU B through Port 2.

**AI Answer**
> The switch receives the frame on Port 1 and looks up the Destination MAC Address (MAC_B) in its MAC address table. Since MAC_B is associated with Port 2, the switch forwards the frame only to Port 2. This is Known Unicast Forwarding.

2. What happens when ECU A sends a frame to an unknown unicast MAC address?

**Original Answer**
> The switch will send the frame to all ECUs that connect to it except the frame sending ECU A. But only the target ECU will accept the frame and give response.

**AI Answer**
> The switch cannot find the destination MAC address in its MAC address table. Therefore, it floods the frame to all eligible ports in the same VLAN except the ingress port (Port 1). All connected devices on those ports may physically receive the frame, but normally only the device whose MAC address matches the destination address accepts it.

3. What happens when ECU A sends a broadcast frame?

**Original Answer**
> The switch will also send the frame to all ECUs that connect to it except the frame sending ECU A. But all the ECUs will accept the frame.

**AI Answer**
> The switch forwards the broadcast frame to all eligible ports in the same VLAN except the ingress port (Port 1). All devices in the same VLAN normally accept the broadcast frame at the Ethernet MAC layer.

4. What is the difference between unknown unicast flooding and broadcast forwarding?

**Original Answer**
> The target address is different. Refer to unknown unicast flooding, the target address is the target ECU's address but the broadcast address is set to target address when broadcast forwarding.

**AI Answer**
> The main difference is the Destination MAC Address and the reason for flooding. 
> - Unknown Unicast Flooding: The destination is an individual MAC address, but the switch does not have a corresponding forwarding entry in its MAC address table.
> - Broadcast Forwarding: The destination MAC address is FF:FF:FF:FF:FF:FF, which represents a broadcast destination.

> Both behaviors forward frames to eligible ports within the same VLAN, except the ingress port.

5. Why is MAC address learning important for efficient frame forwarding?

**Original Answer**
> Because unknown unicast flooding is a low efficient way to forward frame to a target ECU. Unicast is the best way to forward frame to target ECU and switch can use it only when the target ECU address have already been learnt before.

**AI Answer**
> MAC address learning allows the switch to associate source MAC addresses with physical ports. When the destination MAC address is already known, the switch can forward the frame only to the corresponding output port instead of flooding it to multiple ports. This reduces unnecessary network traffic, saves bandwidth, and improves forwarding efficiency.

### Exercise 3: Switch Failure Analysis

Consider the following network:

```text
              Central Computing Unit
                        |
                        |
                Ethernet Backbone
                        |
                        |
               +----------------+
               | Front Zonal     |
               | Controller     |
               |                |
               | Ethernet Switch|
               +---+----+---+---+
                   |    |   |
                   |    |   |
                Camera Radar DoIP
                   ECU  ECU  Gateway
```

Questions:

1. What happens if the Ethernet link between the Camera ECU and the switch fails?

**Original Answer**
> The Camera ECU can not send frame to other ECUs and Other ECUs also can't receive the Camera ECU frames.

**AI Answer**
> The Camera ECU loses its Ethernet connection to the switch. It cannot send Ethernet frames to other devices through this link, and other devices cannot receive frames from the Camera ECU through this connection. However, communication between other devices connected to the same switch may continue normally.

2. What happens if the Ethernet switch itself fails?

**Original Answer**
> The whole automotive network will not work.

**AI Answer**
> All devices directly connected to the failed switch lose their network connectivity through that switch. Other parts of the vehicle network may continue operating if they are connected through independent switches or alternative communication paths. The overall impact depends on the network topology and redundancy design.

3. Which vehicle functions might be affected?

**Original Answer**
> All the devices that connect to the switch will be affected.

**AI Answer**
> Potentially affected functions include:

> - Front camera data transmission.
> - Radar data transmission.
> - ADAS perception and processing functions that depend on these data sources.
> - Communication between the Diagnostic Gateway and connected ECUs.
> - Other vehicle functions that rely on devices connected through the failed switch.

> The actual impact depends on the functional dependencies and network architecture.

4. What additional design information is required to determine the failure impact?

**Original Answer**
> The network topology is required. According to it, we can determine the impact of each link failure.

**AI Answer**
> The following information is required:
> - Overall network topology.
> - Redundant links and alternative communication paths.
> - Switch power supply architecture.
> - ECU communication dependencies.
> - Network routing and failover mechanisms.
> - Criticality of the affected vehicle functions.

5. How could the network architecture reduce the impact of a switch failure?

**Original Answer**
> Don't let all ECUs connect to just one switch, prepare multple swtiches and different zonal ECUs connect to different switch.

**AI Answer**
> The architecture could use redundant switches and independent communication paths for critical ECUs. For example, a critical ECU could have two Ethernet interfaces connected to different switches. The network should also consider independent power supplies and appropriate failover mechanisms to avoid common failure points. Simply adding more switches does not guarantee redundancy if they still depend on the same upstream switch or communication path.

### Exercise 4: Store-and-Forward vs. Cut-Through

Assume an automotive network has strict latency requirements for certain communication flows.

Questions:

1. What is the main difference between Store-and-Forward and Cut-Through switching?

**Original Answer**
> The main difference is that store-and-Forward switching only forward frame after the entire frame has received but cut-Through switching will start forwding when current step needed information received.

**AI Answer**
> The main difference is when the switch starts forwarding an Ethernet frame.
> - Store-and-Forward: The switch receives the entire frame before starting the forwarding process.
> - Cut-Through: The switch starts forwarding the frame after receiving and processing enough header information to determine the forwarding destination.

2. Why can Cut-Through switching reduce forwarding latency?

**Original Answer**
> Because it doesn't need to wait the entire frame received. It will start forwding when current step needed information received.

**AI Answer**
> Cut-Through switching does not need to wait for the entire Ethernet frame to be received. It can start forwarding the frame while the remaining part is still arriving at the ingress port. This allows the ingress and egress operations to overlap, reducing forwarding latency.

3. What is a potential disadvantage of Cut-Through switching?

**Original Answer**
> When switch detect the forwarding frame error, it might already forward part of the frame to the target ECU. So the target ECU need to determine how and add extra logic to deal with the illegel frame.

**AI Answer**
> A potential disadvantage is that the switch may start forwarding a frame before receiving its complete FCS field. Therefore, it cannot complete the full CRC validation before forwarding begins. If the frame is later found to have an FCS error, part or all of the corrupted frame may already have been forwarded to the downstream device. The receiving Ethernet interface normally checks the FCS and discards corrupted frames.

4. Does Cut-Through switching automatically guarantee deterministic end-to-end latency?

**Original Answer**
> No, there are several factors affect end-to-end latency. Such as the entire network architecture, the traffic situation, the switch support maximum in and out forwarding speed. However Cut-Through switching is a good way to decreace latency.

**AI Answer**
> No. Cut-Through switching can reduce forwarding latency, but it does not automatically guarantee deterministic end-to-end latency. End-to-end latency depends on multiple factors, including:
> - Network topology and the number of switch hops.
> - Link speeds.
> - Traffic load and congestion.
> - Queueing delay.
> - QoS scheduling.
> - Switching architecture and forwarding behavior.
> - TSN mechanisms, when required.

5. Which other network factors should be considered when evaluating real-time communication?

**Original Answer**
> There are several factors should be considered:
> - The latency under the worst traffic case of forwading frame.
> - The requirment detail of the real-time communication.
> - The entire network architecture, how many links and how long have to go through when forwarding frame to target devices.

**AI Answer**
> Important factors include:
> - Worst-case end-to-end latency under heavy traffic conditions.
> - Jitter and latency variation.
> - Queueing delay and congestion.
> - Link bandwidth and utilization.
> - Network topology and the number of forwarding hops.
> - QoS and TSN scheduling mechanisms.
> - The actual real-time communication requirements, such as deadlines, transmission periods, and acceptable packet loss.

### Exercise 5: Automotive Ethernet Switch Design

You are designing the Ethernet network for a Front Zonal Controller.

The connected devices include:

- Two 100BASE-T1 Camera ECUs.
- Two 100BASE-T1 Radar ECUs.
- One 1000BASE-T1 uplink to the Central Computing Platform.
- One Diagnostic Gateway.

Discuss:

1. How many Ethernet ports are required?

**Original Answer**
> Four ports

**AI Answer**
> A total of six Ethernet ports are required:
> - Two ports for the 100BASE-T1 Camera ECUs.
> - Two ports for the 100BASE-T1 Radar ECUs.
> - One port for the 1000BASE-T1 uplink to the Central Computing Platform.
> - One port for the Diagnostic Gateway.

> This assumes the Diagnostic Gateway is a separate device rather than an integrated function of the switch.

2. What port speeds should be supported?

**Original Answer**
> 1Gb/s port speeds should be support.

**AI Answer**
> The switch should support:
> - Four 100BASE-T1 ports for the Camera and Radar ECUs.
> - One 1000BASE-T1 port for the Central Computing uplink.
> - One port for the Diagnostic Gateway, with its speed determined by the communication requirements.

> A higher-speed interface may be considered for future expansion if justified by the system requirements.

3. What factors should be considered when calculating the required uplink bandwidth?

**Original Answer**
> The required speed under the worst traffic case of forwading frame and the real speed the switch can provide should be considered. Such as multple ECUs send frames to the Central Computing Platform at a same time.

**AI Answer**
> The following factors should be considered:
> - The maximum traffic generated by each connected ECU.
> - Simultaneous traffic from multiple ECUs.
> - Worst-case traffic conditions.
> - Ethernet and higher-layer protocol overhead.
> - Diagnostic and other additional traffic.
> - Traffic bursts and bandwidth headroom.
> - Future network expansion requirements.

> For example, four 100BASE-T1 devices could theoretically generate up to 400 Mbps of combined ingress traffic if they all transmit toward the Central Computing Platform simultaneously. The 1000BASE-T1 uplink provides sufficient nominal bandwidth for these four links under this simplified assumption, but the complete traffic profile must still be evaluated.

4. What could happen if the combined ingress traffic exceeds the uplink capacity?

**Original Answer**
> It depends on the switch hardware design and configration. It might make ingress await until egress free again or discard the rest of the ingress traffic when timeout.

**AI Answer**
> The ingress traffic may accumulate in the switch's egress queues and buffers because the uplink cannot transmit all incoming data immediately. If the congestion continues and the available buffer space is exhausted, the switch may drop frames. This can increase latency, cause packet loss, and affect time-sensitive communication. Some switches may also support flow control mechanisms, depending on their hardware capabilities and network configuration.

5. What switch capabilities would help manage congestion?

**Original Answer**
> Buffering, VLAN, Qos and hight speed internal processing and forwarding ability would help.

**AI Answer**
> Useful capabilities include:
> - Sufficient buffer capacity.
> - Egress queue management.
> - QoS scheduling and traffic prioritization.
> - Traffic shaping and policing.
> - Adequate internal switching capacity.
> - Traffic monitoring and congestion statistics.

> VLAN can help with network segmentation and traffic management, but it does not directly increase bandwidth or eliminate congestion.

6. Would you consider Store-and-Forward or Cut-Through switching? Explain your reasoning.

**Original Answer**
> Which one I choose is depends on the requirement. Both of them have strenths and weaknesses. Store-and-Forward switching can make the forwarding process more safe and Cut-Through switching is a good way of decresing lantancy.

**AI Answer**
> The choice depends on the system requirements. Store-and-Forward provides the ability to receive the complete frame and validate its FCS before forwarding it. This helps prevent corrupted frames from being forwarded to downstream devices. Cut-Through can reduce forwarding latency because it starts forwarding before the complete frame has been received. The final choice should consider latency requirements, data integrity, traffic conditions, switch capabilities, and overall network reliability.

7. What monitoring and diagnostic capabilities would be useful during vehicle development and testing?

**Original Answer**
> Port mirroring and Fault monitoring would be useful.

**AI Answer**
> Useful capabilities include:
> - Port Mirroring for Ethernet traffic analysis.
> - RX/TX frame counters.
> - CRC/FCS error counters.
> - Dropped frame counters.
> - Port link status monitoring.
> - Buffer utilization and queue congestion monitoring.
> - Traffic statistics and diagnostic logs.

> These capabilities help engineers analyze communication behavior, identify network bottlenecks, and troubleshoot Ethernet connectivity problems.

## 10. Troubleshooting Scenarios

### Scenario 1: Unknown Unicast Flooding

An ECU sends frames to a destination MAC address that is not present in the switch's MAC address table.

Expected behavior:

- The switch may flood the frame to eligible ports within the relevant VLAN.
- If the destination ECU responds, the switch may learn its source MAC address.
- Subsequent frames may be forwarded as known unicast traffic.

Things to investigate:

- Whether the destination ECU is connected.
- Whether the destination MAC address is correct.
- Whether the relevant VLAN configuration is correct.
- Whether MAC address learning is enabled and functioning.

### Scenario 2: Unexpected Frame Drops

Multiple cameras transmit data through a Zonal Controller toward the Central Computing Platform.

Some frames are missing during high traffic conditions.

Possible causes:

- Insufficient uplink bandwidth.
- Switch buffer congestion.
- Queue configuration problems.
- Traffic scheduling issues.
- Physical link errors.
- Incorrect port configuration.

Useful investigation methods:

- Check switch port statistics.
- Check frame drop counters.
- Check link status and error counters.
- Capture traffic through Port Mirroring.
- Analyze traffic load and frame timing with Wireshark.

### Scenario 3: ECU Cannot Communicate with Another ECU

Two ECUs are physically connected to the same Ethernet switch, but communication fails.

Possible causes:

- Incorrect VLAN membership.
- Incorrect MAC address learning.
- Incorrect IP configuration.
- Missing Layer 3 routing.
- Access control or filtering rules.
- Physical link failure.
- Application or transport-layer communication problems.

Troubleshooting should proceed through the network layers rather than assuming that every communication problem is caused by the switch.

## 11. Key Takeaways

- An Ethernet switch primarily operates at Layer 2 and forwards Ethernet frames based on MAC addresses.
- MAC address learning allows a switch to build its forwarding database dynamically.
- Known unicast frames are normally forwarded to a specific output port.
- Unknown unicast frames may be flooded within the eligible VLAN ports.
- Broadcast frames are normally forwarded within the relevant VLAN.
- Multicast forwarding may use mechanisms such as IGMP or MLD snooping.
- The switching fabric connects ingress and egress processing paths.
- Store-and-Forward switching receives the complete frame before forwarding.
- Cut-Through switching may begin forwarding before receiving the complete frame.
- Managed switches provide configuration, monitoring, and traffic management capabilities.
- Automotive switch design must consider bandwidth, latency, congestion, reliability, environmental requirements, and cybersecurity.

## 12. Review Questions

1. What is the primary responsibility of an Ethernet switch?
2. How does a switch learn MAC addresses?
3. What information is stored in a MAC address table?
4. What is the difference between known unicast and unknown unicast forwarding?
5. Why are broadcast frames normally limited to a VLAN?
6. What is the purpose of the switching fabric?
7. What is the difference between ingress and egress processing?
8. Why does Store-and-Forward switching generally introduce more forwarding latency than Cut-Through switching?
9. What is Port Mirroring, and why is it useful during vehicle network development?
10. Why is buffer management important in an automotive Ethernet switch?
11. Does a high-speed Ethernet port guarantee sufficient total switch forwarding capacity?
12. Why can an Ethernet switch become a critical failure point in a Zonal Architecture?

## 13. Further Reading

### Ethernet Fundamentals

- IEEE 802.3 — Ethernet.
- IEEE 802.1Q — Bridges and Bridged Networks, including VLAN and traffic priority mechanisms.

### Automotive Ethernet

- OPEN Alliance — Automotive Ethernet specifications and technical resources.
- NXP — Automotive Ethernet Switch and Networking documentation.
- Marvell — Automotive Ethernet Switch product and technical documentation.
- Infineon — Automotive Ethernet networking solutions.

### Network Analysis

- Wireshark User Guide.
- Wireshark Display Filter Reference.
- Ethernet frame analysis and switch port mirroring documentation.

### Related Topics for Future Lessons

- VLAN and Network Segmentation.
- IP Network Architecture.
- Automotive Ethernet Gateway.
- TSN and Real-Time Ethernet Communication.
- Network Analysis and Troubleshooting.

## 14. Scope and Technical Notes

This lesson describes general Ethernet switch concepts and common implementation approaches.

The exact internal architecture, forwarding behavior, buffering strategy, supported switching methods, management interfaces, and security capabilities vary among switch vendors and product families.

The descriptions should not be interpreted as requirements that every automotive Ethernet switch must implement all listed features.

For actual vehicle development, refer to the relevant IEEE standards, OPEN Alliance specifications, semiconductor vendor documentation, and OEM network architecture requirements.