# Lesson 1 — Automotive Ethernet Network Topology

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Understand the fundamental concepts of Automotive Ethernet network topology.
- Distinguish between physical topology and logical topology.
- Understand common automotive network architectures: distributed, domain-based, zonal, and centralized architectures.
- Explain the roles of Ethernet switches, gateways, domain controllers, and zonal controllers.
- Understand why automotive E/E architectures are evolving toward centralized computing and zonal networking.
- Analyze the advantages and trade-offs of different network architectures.
- Understand where Automotive Ethernet and traditional CAN networks coexist in modern vehicles.

The goal is not simply to memorize different network topologies. You should be able to understand why an automotive network is designed in a particular way and what engineering considerations influence that design.

---

## 2. Prerequisites

The following concepts are useful for this lesson:

| Concept | Description |
|---|---|
| ECU | Electronic Control Unit |
| CAN | Controller Area Network |
| Ethernet | A family of wired networking technologies |
| MAC Address | Layer 2 hardware address |
| IP Address | Layer 3 logical network address |
| Ethernet Switch | A Layer 2 device that forwards Ethernet frames |
| Gateway | A device that connects different networks or communication domains |
| PHY | Physical-layer transceiver |
| DoIP | Diagnostics over Internet Protocol |

### 2.1 A Basic Automotive Ethernet Connection

A typical Automotive Ethernet connection consists of two Ethernet-capable nodes connected through a physical link.

```text
+----------------+                     +----------------+
|     ECU A      |                     |     ECU B      |
|                |                     |                |
| Application    |                     | Application    |
| Ethernet MAC   |                     | Ethernet MAC   |
| Ethernet PHY   |                     | Ethernet PHY   |
+-------+--------+                     +--------+-------+
        |                                       |
        +=========== Ethernet Link ============+
```

In many automotive implementations, 100BASE-T1 or 1000BASE-T1 is used for communication over a single balanced twisted pair.

Unlike conventional Ethernet connections that commonly use multiple wire pairs, these automotive PHY technologies are designed for automotive cabling requirements.

A critical point:

**100BASE-T1 and 1000BASE-T1 links are point-to-point connections.**

Multiple ECUs are generally interconnected through Ethernet switches rather than by directly connecting multiple nodes to the same physical T1 link.

---

## 3. Physical Topology vs. Logical Topology

Before studying automotive network architectures, it is important to distinguish between physical and logical topology.

### 3.1 Physical Topology

Physical topology describes how devices are physically connected.

It answers questions such as:

- Where are the ECUs installed?
- Which ECU is connected to which Ethernet switch?
- How many Ethernet links are required?
- Where are the switches located?
- How are the communication cables routed?

Example:

```text
       +---------+
       | Switch  |
       +----+----+
            |
     +------+------+
     |      |      |
    ECU A  ECU B  ECU C
```

This is a simplified physical star topology.

### 3.2 Logical Topology

Logical topology describes how devices communicate, regardless of their exact physical connections.

It answers questions such as:

- Which ECUs belong to the same VLAN?
- Which devices can communicate directly?
- Which traffic must pass through a gateway?
- Which devices belong to the same IP subnet?
- Which communication paths are permitted?

For example, several ECUs may be connected to the same physical Ethernet switch but assigned to different VLANs.

```text
             +----------------+
             | Ethernet Switch|
             +----------------+
                |          |
           VLAN 10      VLAN 20
                |          |
             ECU A       ECU B
                |          |
             ECU C       ECU D
```

Although all four ECUs share the same physical switch, VLAN configuration logically separates their Layer 2 traffic.

### 3.3 Why This Distinction Matters

Physical connectivity does not automatically mean logical connectivity.

Two ECUs may be physically connected to the same switch but unable to communicate directly because they belong to different VLANs.

Similarly, two ECUs in different physical locations may communicate through multiple switches while remaining within the same logical network.

**Engineering takeaway:**

Always analyze both physical and logical topology when investigating an automotive communication problem.

---

## 4. Common Automotive Network Architectures

Automotive E/E architectures have evolved as the number of ECUs, software functions, and communication requirements has increased.

Four architectural patterns are particularly important:

1. Distributed Architecture
2. Domain Architecture
3. Zonal Architecture
4. Centralized Computing Architecture

These patterns are not mutually exclusive. Real vehicles often combine elements of several architectures.

### 4.1 Distributed Architecture

In a traditional distributed architecture, individual ECUs are responsible for specific vehicle functions.

Examples include:

- Engine Control Module
- Transmission Control Module
- ABS / ESC Controller
- Airbag Control Module
- Body Control Module
- HVAC Controller
- Instrument Cluster

A simplified illustration:

```text
                  +----------------+
                  |   CAN Network  |
                  +-------+--------+
                          |
             +------------+------------+
             |            |            |
         +---+---+    +---+---+    +---+---+
         | ECU A |    | ECU B |    | ECU C |
         +-------+    +-------+    +-------+
```

In this architecture, ECUs may communicate through CAN, LIN, or other vehicle networks.

#### Characteristics

- Functions are distributed across multiple ECUs.
- Each ECU typically has a relatively well-defined responsibility.
- Communication is often based on CAN or LIN.
- Hardware and software are frequently developed around individual vehicle functions.

#### Advantages

- Clear functional separation.
- Mature development and validation processes.
- Relatively straightforward replacement of individual ECUs.
- Suitable for systems with limited communication requirements.

#### Limitations

- Increasing ECU count increases wiring complexity.
- Similar hardware and software capabilities may be duplicated across ECUs.
- Cross-domain communication becomes more complicated.
- Software updates and integration may require coordination across many ECUs.
- High-bandwidth data exchange is difficult to support efficiently using traditional low-speed vehicle networks.

As vehicle functions become more software-intensive, these limitations become increasingly important.

---

### 4.2 Domain Architecture

Domain Architecture groups vehicle functions into functional domains.

Typical domains include:

| Domain | Typical Functions |
|---|---|
| Powertrain | Engine, transmission, propulsion control |
| Chassis | ABS, ESC, steering, suspension |
| Body | Doors, windows, lighting, seats |
| ADAS | Camera, radar, perception, driver assistance |
| Infotainment | IVI, audio, navigation, connectivity |

Each domain may have a domain controller responsible for coordinating communication and functions within that domain.

A simplified architecture:

```text
                     +-------------------+
                     |   Central Gateway |
                     +---------+---------+
                               |
          +--------------------+--------------------+
          |                    |                    |
     +----+-----+         +----+-----+         +----+-----+
     | Powertrain|         |  Chassis |         |   ADAS   |
     |  Domain   |         |  Domain  |         |  Domain  |
     +----+-----+         +----+-----+         +----+-----+
          |                    |                    |
       +--+--+              +--+--+              +--+--+
       | ECU |              | ECU |              | ECU |
       +-----+              +-----+              +-----+
```

The diagram is conceptual. A real implementation may contain additional switches, gateways, buses, and controllers.

#### Characteristics

- ECUs are grouped according to vehicle functions.
- Domain controllers coordinate communication and processing within their domains.
- A central gateway may connect multiple domains.
- Ethernet is increasingly used for high-bandwidth communication between domains.
- CAN and LIN remain important for many local control functions.

#### Advantages

- Better functional organization.
- Reduced complexity compared with completely independent ECU communication.
- Easier coordination of domain-level software functions.
- Supports high-bandwidth communication between selected domains.
- Provides a transition path toward more centralized computing.

#### Limitations

- Multiple domain controllers still exist.
- Wiring and ECU distribution can remain complex.
- Functional boundaries may not match the physical locations of ECUs.
- Communication between domains requires careful gateway and network design.
- Hardware and software integration across domains can still be challenging.

#### Engineering Consideration

A domain controller is primarily associated with a functional grouping.

For example, an ADAS domain controller may process information from cameras and radar sensors, even if those sensors are installed in different physical areas of the vehicle.

This distinction becomes important when comparing domain and zonal architectures.

---

### 4.3 Zonal Architecture

Zonal Architecture groups vehicle connectivity according to physical location rather than primarily according to vehicle function.

A vehicle may contain several zonal controllers, such as:

- Front Left Zone
- Front Right Zone
- Rear Left Zone
- Rear Right Zone

Each zonal controller connects to nearby sensors, actuators, and ECUs.

The zonal controllers then communicate with centralized computing platforms through an Ethernet backbone.

Example:

```text
                 +------------------------+
                 | Central Computing Unit |
                 +-----------+------------+
                             |
                     Ethernet Backbone
                             |
          +------------------+------------------+
          |                  |                  |
     +----+----+        +----+----+        +----+----+
     | Front   |        | Rear    |        | Central |
     | Left    |        | Left    |        | Gateway |
     | Zone    |        | Zone    |        | / Switch|
     +----+----+        +----+----+        +----+----+
          |                  |                  |
      +---+---+          +---+---+          +---+---+
      |       |          |       |          |       |
    Sensor  ECU        Sensor  ECU        Other   ECU
```

This is an illustrative architecture. Actual designs may use different numbers of zones, controllers, switches, and central computing units.

#### Why Zonal Architecture?

Consider a traditional vehicle with many ECUs distributed throughout the vehicle.

A sensor installed near the front-left corner may require a long cable connection to an ECU installed near the center or rear of the vehicle.

As the number of functions increases, the wiring harness becomes more complex.

Zonal Architecture attempts to address this by placing local controllers closer to the devices they connect.

Instead of routing every individual signal to a central or domain-specific ECU, nearby devices can connect to a local zonal controller.

The zonal controller then communicates with central computing resources through a vehicle backbone.

#### Advantages

- Can reduce wiring harness complexity and cable length.
- Groups connectivity according to physical location.
- Supports centralized software and computing functions.
- Facilitates high-bandwidth communication through an Ethernet backbone.
- Can improve hardware reuse and platform scalability.
- Provides a more flexible foundation for software-defined vehicles.

#### Limitations

- Requires careful design of the Ethernet backbone.
- Zonal controllers may become important communication bottlenecks.
- Power distribution and network redundancy require careful consideration.
- Real-time communication requirements must be managed across the network.
- Migration from legacy ECU architectures can be complex.

#### Engineering Consideration

Zonal Architecture does not mean that all vehicle functions are moved into zonal controllers.

A zonal controller may primarily provide local I/O aggregation, communication forwarding, and power distribution-related functions.

High-performance functions may still execute on central computing platforms or dedicated domain controllers.

---

### 4.4 Centralized Computing Architecture

Centralized Computing Architecture moves selected high-performance computing functions into one or more powerful computing platforms.

Instead of relying on many independent function-specific ECUs, several software functions may run on shared computing hardware.

Example:

```text
             +---------------------------+
             |   Central Computing      |
             |       Platform           |
             |                           |
             |  ADAS Software            |
             |  Vehicle Control          |
             |  Data Processing          |
             |  Application Services     |
             +-------------+-------------+
                           |
                    Ethernet Backbone
                           |
             +-------------+-------------+
             |             |             |
          Zonal A       Zonal B       Zonal C
             |             |             |
          Sensors       Actuators      Local ECUs
```

#### Characteristics

- Multiple software functions can share computing resources.
- Central computing platforms provide significant processing capabilities.
- High-bandwidth Ethernet links connect central computing and zonal systems.
- Software functions become less tightly coupled to individual hardware ECUs.
- Virtualization and hardware abstraction may be used depending on the implementation.

#### Advantages

- Reduced duplication of computing hardware.
- More flexible software deployment.
- Better support for complex software functions.
- Potentially simplified vehicle-level software integration.
- Improved scalability for future software features.

#### Limitations

- Greater dependence on central computing platforms.
- More complex software integration and resource management.
- Higher requirements for fault containment and system safety.
- Increased importance of network availability and redundancy.
- Requires careful management of cybersecurity and system-level dependencies.

**Important distinction:**

Centralized Computing Architecture and Zonal Architecture are complementary concepts.

Zonal Architecture describes how vehicle connectivity is organized spatially.

Centralized Computing Architecture describes how computing functions are consolidated.

A modern vehicle may use both simultaneously.

---

## 5. Comparing the Four Architectures

| Aspect | Distributed | Domain | Zonal | Centralized |
|---|---|---|---|---|
| Main grouping | Individual functions | Functional domains | Physical locations | Computing resources |
| ECU organization | Many independent ECUs | Domain controllers + ECUs | Zonal controllers + local devices | Central computing platforms |
| Network structure | Multiple local buses | Domain networks | Zonal networks + backbone | High-bandwidth backbone |
| Ethernet importance | Limited or selective | Increasing | High | High |
| Wiring complexity | Can be high | Moderate to high | Designed to reduce wiring complexity | Depends on zonal implementation |
| Software integration | ECU-oriented | Domain-oriented | Location-oriented connectivity | Platform-oriented |
| Scalability | Limited by ECU proliferation | Improved | Improved | Potentially high |

These are general architectural tendencies, not universal requirements.

Different OEMs may implement different combinations depending on vehicle class, cost, performance, safety, and platform strategy.

---

## 6. Automotive Ethernet Network Topologies

The architecture describes how vehicle functions and computing resources are organized.

Network topology describes how network devices are interconnected.

Several physical topologies are relevant to Automotive Ethernet.

### 6.1 Star Topology

In a star topology, multiple devices connect to a central Ethernet switch.

```text
                   +----------+
                   |  Switch  |
                   +----+-----+
                        |
          +-------------+-------------+
          |             |             |
        ECU A         ECU B         ECU C
```

#### Characteristics

- Each ECU has a separate physical link to the switch.
- Communication between ECUs passes through the switch.
- The switch forwards frames based on MAC address information.
- Each link can operate independently.

#### Advantages

- Easy to add or remove individual endpoints.
- A failure of one endpoint link does not necessarily affect other links.
- Centralized monitoring and configuration are possible.
- Suitable for connecting multiple ECUs in a local network.

#### Limitations

- The central switch may become a single point of failure.
- The switch must provide enough ports and switching capacity.
- More centralized cabling may be required.

#### Automotive Application

A zonal controller or domain controller may contain an integrated Ethernet switch that connects several local ECUs.

---

### 6.2 Cascaded Switch Topology

Multiple Ethernet switches can be connected together to build a larger network.

```text
             +----------------+
             |  Main Switch   |
             +---+--------+---+
                 |        |
           +-----+        +-----+
           |                     |
      +----+----+           +----+----+
      | Switch A|           | Switch B|
      +----+----+           +----+----+
           |                     |
        +--+--+                +--+--+
        |     |                |     |
      ECU A ECU B            ECU C ECU D
```

#### Characteristics

- Switches are interconnected through Ethernet links.
- The network can cover multiple vehicle areas.
- Multiple local networks can connect to a central backbone.
- Switch placement can be optimized according to physical installation.

#### Advantages

- Supports larger network sizes.
- Allows flexible network expansion.
- Reduces the need to connect every ECU directly to one central switch.
- Can support zonal and domain-based network structures.

#### Limitations

- Additional switch hops may increase latency.
- Network configuration becomes more complex.
- Incorrect VLAN or forwarding configuration can affect communication.
- Backbone bandwidth must be considered carefully.

#### Engineering Considerations

When designing cascaded switch networks, consider:

- Number of switch hops.
- Link bandwidth.
- Traffic load.
- VLAN configuration.
- Latency requirements.
- Fault isolation.
- Network redundancy.

---

### 6.3 Ring Topology

In a ring topology, network devices or switches are connected in a closed loop.

```text
        +----------+       +----------+
        | Switch A |-------| Switch B |
        +----+-----+       +-----+----+
             |                   |
             |                   |
        +----+-----+       +-----+----+
        | Switch D |-------| Switch C |
        +----------+       +----------+
```

A ring can provide an alternative communication path when one link fails, provided the network implements an appropriate redundancy mechanism.

However, a physical ring does not automatically guarantee redundancy.

The switching protocol, network configuration, and supported recovery behavior determine whether communication can continue after a failure.

#### Advantages

- Can provide an alternative communication path.
- Can improve network resilience when correctly designed.
- May reduce the impact of a single link failure.

#### Limitations

- Requires redundancy mechanisms.
- Recovery behavior must meet application requirements.
- Configuration and troubleshooting can be more complicated.
- A network loop must be handled correctly.

#### Automotive Application

Ring-based network designs may be considered where network availability and link redundancy are important.

The actual topology and redundancy mechanism depend on the OEM's network architecture.

---

## 7. The Role of Ethernet Switches and Gateways

Understanding the difference between a switch and a gateway is essential for automotive network architecture.

### 7.1 Ethernet Switch

An Ethernet switch primarily operates at Layer 2 of the OSI model.

Its main responsibility is forwarding Ethernet frames between ports.

Typical functions include:

- MAC address learning.
- MAC address table management.
- Unicast frame forwarding.
- Broadcast and multicast forwarding.
- VLAN-based traffic separation.
- Port configuration.
- Traffic prioritization, depending on supported features.

Simplified forwarding process:

```text
       Ethernet Frame Arrives
                 |
                 v
       Read Destination MAC
                 |
                 v
       Search MAC Address Table
                 |
          +------+------+
          |             |
       Entry Found   No Entry
          |             |
          v             v
    Forward to      Flood within
    Destination    Applicable VLAN
       Port
```

The actual forwarding behavior depends on the switch configuration and frame type.

### 7.2 Gateway

A gateway connects different networks or communication domains.

Depending on the architecture, a gateway may perform:

- Layer 2 bridging.
- Layer 3 IP routing.
- Protocol conversion.
- Communication filtering.
- Network security enforcement.
- Diagnostics routing.
- Communication between CAN and Ethernet networks.

For example:

```text
        Ethernet Network
                |
                |
        +-------+-------+
        | Automotive    |
        | Gateway       |
        +-------+-------+
                |
                |
           CAN Network
```

The gateway may route or translate communication between Ethernet and CAN networks.

The exact behavior depends on the gateway design and supported protocols.

### 7.3 Switch vs. Gateway

| Item | Ethernet Switch | Gateway |
|---|---|---|
| Main purpose | Forward Ethernet frames | Connect different networks |
| Typical OSI layer | Layer 2 | Layer 2, Layer 3, or higher |
| MAC learning | Common | Depends on implementation |
| IP routing | Not normally a basic L2 switch function | Common in L3 gateways |
| Protocol conversion | Not normally | Possible |
| CAN/Ethernet communication | Not directly | Possible |
| Traffic filtering | VLAN and switch policies | Network and application-level policies |

A modern automotive device may combine switch and gateway functions in one hardware platform.

Therefore, the physical device name alone does not always tell you its complete networking responsibilities.

---

## 8. Automotive Ethernet in a Modern Vehicle

Let's consider a simplified modern vehicle architecture.

The vehicle contains:

- Central Computing Unit
- ADAS Controller
- IVI System
- Telematics Control Unit
- Front Zonal Controller
- Rear Zonal Controller
- Multiple CAN-based ECUs

A conceptual network:

```text
                   +----------------------+
                   |  Central Computing   |
                   |        Unit          |
                   +----------+-----------+
                              |
                       Ethernet Backbone
                              |
                +-------------+-------------+
                |                           |
          +-----+------+              +-----+------+
          | Front Zone |              | Rear Zone  |
          | Controller |              | Controller |
          +-----+------+              +-----+------+
                |                           |
        +-------+-------+           +-------+-------+
        |       |       |           |       |       |
      Sensor  ECU A   ECU B       Sensor  ECU C   ECU D
                |                           |
              CAN Bus                     CAN Bus

                +-----------------------------+
                |                             |
           +----+----+                   +----+----+
           |   ADAS  |                   |   IVI   |
           | System  |                   | System  |
           +---------+                   +---------+
```

This diagram is intentionally simplified.

A real vehicle may have dedicated switches, separate VLANs, redundant links, additional gateways, and more complex communication paths.

### 8.1 Why Use Ethernet?

Modern vehicles generate increasing amounts of data.

Examples include:

- Camera image data.
- Radar processing data.
- High-resolution sensor information.
- Infotainment data.
- Software update packages.
- Diagnostic communication.
- Vehicle data exchanged between central computing platforms.

Traditional CAN networks remain useful for many control applications, but their bandwidth is insufficient for some high-volume data communication requirements.

Automotive Ethernet provides higher bandwidth and supports IP-based communication.

### 8.2 Why Keep CAN?

Ethernet does not simply replace CAN.

CAN remains useful for:

- Low-bandwidth control communication.
- Existing ECU platforms.
- Cost-sensitive applications.
- Mature automotive communication functions.
- Systems that do not require high data throughput.

A modern vehicle may use several communication technologies simultaneously:

| Technology | Typical Application |
|---|---|
| LIN | Low-cost local body electronics |
| CAN / CAN FD | Vehicle control and ECU communication |
| Automotive Ethernet | High-bandwidth communication and IP networking |
| Automotive Ethernet TSN | Time-sensitive communication where supported |

The appropriate technology depends on application requirements.

---

## 9. Engineering Considerations

When designing an automotive network architecture, engineers must consider more than bandwidth.

### 9.1 Bandwidth

Different applications have different bandwidth requirements.

For example:

| Application | Typical Network Consideration |
|---|---|
| Body control | Often relatively low bandwidth |
| Vehicle diagnostics | Usually modest bandwidth |
| Infotainment | Medium to high bandwidth |
| Camera data | Potentially high bandwidth |
| Sensor fusion | Potentially high bandwidth |
| Software updates | Large data transfer requirements |

The required bandwidth depends on the number of streams, data rate, protocol overhead, and application behavior.

A network should be designed with sufficient capacity and appropriate traffic management.

### 9.2 Latency

Latency is the time required for data to travel from the sender to the receiver.

Factors include:

- PHY transmission time.
- Switch forwarding delay.
- Number of network hops.
- Queueing delay.
- Traffic congestion.
- Processing time at intermediate devices.

A high-bandwidth network does not automatically guarantee low latency.

For real-time applications, latency and jitter must be analyzed against application requirements.

### 9.3 Reliability and Redundancy

Automotive networks must consider communication availability and fault tolerance.

Potential failure scenarios include:

- Ethernet cable disconnection.
- Switch failure.
- ECU failure.
- Power supply failure.
- Incorrect network configuration.
- Communication congestion.

Possible design approaches include:

- Redundant communication paths.
- Redundant switches.
- Fault detection and recovery mechanisms.
- Network segmentation.
- Independent power supplies for critical components, where required.

Redundancy must be designed and validated as a system-level feature.

### 9.4 Wiring Harness Complexity

The physical installation of network devices affects:

- Cable length.
- Vehicle weight.
- Connector count.
- Manufacturing cost.
- Assembly complexity.
- Maintenance and repair.

Zonal Architecture can help reduce wiring complexity by placing connectivity closer to local devices.

However, the actual benefit depends on vehicle layout and the number and type of connections.

### 9.5 Scalability

An automotive platform may support multiple vehicle models and feature configurations.

A scalable network architecture should consider:

- Adding new ECUs.
- Supporting new software features.
- Increasing bandwidth.
- Reusing hardware platforms.
- Supporting different vehicle configurations.

This is one reason why network architecture has become increasingly important in Software-Defined Vehicle development.

### 9.6 Cybersecurity

Network connectivity increases the importance of cybersecurity.

Design considerations include:

- Network segmentation.
- Access control.
- Secure communication.
- Firewall policies.
- Secure diagnostics.
- Software update security.
- Monitoring and intrusion detection.

VLANs can provide logical traffic separation, but **VLANs alone are not a complete cybersecurity solution**.

Security policies must be implemented at appropriate network and system layers.

---

## 10. Connection to DoIP

Since we have already studied DoIP, let's connect it to the vehicle network architecture.

A typical diagnostic communication path may look like this:

```text
+--------------------+
| External Diagnostic|
| Tester             |
+---------+----------+
          |
          |
     Ethernet Link
          |
          v
+--------------------+
| Vehicle Ethernet   |
| Interface / Gateway|
+---------+----------+
          |
          |
    Vehicle Network
          |
          v
+--------------------+
| Target ECU         |
| DoIP Entity        |
+--------------------+
```

Depending on the vehicle architecture, the diagnostic communication path may include:

- An external diagnostic connector.
- A vehicle communication interface.
- An Ethernet switch.
- A central gateway.
- A DoIP entity.
- A target ECU.

The diagnostic tester may use Vehicle Identification and Routing Activation procedures to establish communication with the target DoIP entity.

### Important Distinction

The physical network topology determines how devices are connected.

The logical network configuration determines how traffic is separated and forwarded.

The DoIP protocol defines diagnostic communication behavior over IP.

These are related, but they are not the same thing.

For example:

- An Ethernet switch forwards frames.
- An IP router forwards packets between IP networks.
- A DoIP entity handles DoIP protocol messages.
- A diagnostic gateway may provide routing between diagnostic networks.

A device may implement multiple roles, depending on the vehicle design.

---

## 11. Practical Exercise — Analyze an Automotive Network

### Exercise 1: Identify the Architecture

Consider the following vehicle:

- One Central Computing Unit.
- Two Zonal Controllers.
- One ADAS Controller.
- One IVI System.
- Several CAN-based ECUs.
- Multiple Ethernet-connected sensors.

Questions:

1. Which architectural pattern does this vehicle primarily represent?

**Original Answer**
> centralized computing architechture

**AI Answer**
> Zonal Architecture with Centralized Computing

2. What is the role of each Zonal Controller?

**Original Answer**
>Interconnecting ECUs nearby and manage request/response between Central Computing Unit and ECUs throw high speed network.

**AI Answer**
> Each Zonal Controller aggregates the connections of nearby ECUs, sensors, and actuators. It manages local I/O and provides network connectivity to the Central Computing Unit through a high-speed Automotive Ethernet backbone. Depending on the implementation, it may also provide gateway functionality between CAN/LIN and Ethernet networks.

3. Which components are likely to require high-bandwidth Ethernet communication?

**Original Answer**
> - One Central Computing Unit
> - Two Zonal Controllers
> - One ADAS Controller
> - One IVI System
> - Multiple Ethernet-connected sensors

**AI Answer**
> The Central Computing Unit, ADAS Controller, IVI System, and Ethernet-connected cameras are likely to require high-bandwidth Ethernet communication. The Zonal Controllers also need sufficient Ethernet uplink bandwidth to handle aggregated traffic from their connected devices. The actual bandwidth requirements depend on the data rates and communication patterns of each device.

4. Which components may continue to use CAN?

**Original Answer**
> Several CAN-based ECUs

**AI Answer**
> Several conventional ECUs may continue to use CAN or CAN FD, especially those that exchange relatively small amounts of control and status information.

5. What are the advantages of connecting local devices through Zonal Controllers?

**Original Answer**
> - Decresing wiring complexity
> - ECUs that managed by Zonal Controllers can still use exsited classic networks(such as CAN/LIN)
> - Using High speed network become possible between Zonal Controllers and cetralized computing unit

**AI Answer**
> - Reduces wiring complexity by aggregating connections from nearby devices.
> - Allows existing ECUs to continue using conventional networks such as CAN, CAN FD, and LIN.
> - Enables high-speed communication between Zonal Controllers and the Central Computing Unit through an Automotive Ethernet backbone.
> - Improves hardware reuse and platform scalability across different vehicle models.

### Exercise 2: Analyze the Physical Topology

Assume the Front Zonal Controller contains an Ethernet switch.

It connects:

- Front Camera ECU.
- Front Radar ECU.
- Central Computing Unit.
- Diagnostic Gateway.

Questions:

1. What physical topology is used around the switch?

**Original Answer**
> Cascaded Switch Topoloty

A conceptual network:

```text
                   +----------------------+
                   |  Central Computing   |
                   |        Unit          |
                   +----------+-----------+
                              |
                       Ethernet Backbone
                              |
                              | 
                     +--------+---------+ 
                     |    Front Zone    |
                     |    Controller    |
                     |    contains an   |
                     |  Ethernet switch |
                     +--------+---------+ 
                              |
               +--------------+--------------------+ 
               |              |                    | 
     Diagnostic Gateway  Front Camera ECU   Front Radar ECU
               |
           CAN Bus
               |
      +------------------+
      |                  |
 +----+----+        +----+----+
 |  other  |        | other   |
 | System  |        | System  |
 +---------+        +---------+
```

**AI Answer**
> The devices connected to the Ethernet switch form a Star Topology. If the Front Zonal Controller's switch is connected to another Ethernet switch upstream, the overall network may also form a Cascaded Switch Topology.

2. What happens if the link between the Front Zonal Controller and the Front Camera ECU fails?

**Original Answer**
> - If this fail is caused by the Front Camera ECU or the link between the Front Zonal Controller and the Front Camera ECU. The Front Zonal Controller can still communicate with other devices properly, then other links will keep working normally.

> - If this fail is caused by the Front Zonal Controller, it might mean the Front Zonal Controller also can not forword messages to other links. So in this case, all the links among the Front Zonal Controller and other devices will stop working.

**AI Answer**
> - If the failure is limited to the Front Camera ECU or its Ethernet link, the other devices can generally continue communicating normally, provided that the Ethernet switch and their respective links are still operational.

> - If the Ethernet switch itself fails or the entire Front Zonal Controller loses power, communication through that switch may be interrupted. As a result, multiple connected devices may lose connectivity to each other and to the Central Computing Unit.

3. Does the failure necessarily affect communication between the Radar ECU and the Central Computing Unit?

**Original Answer**
>No, it doesn't.

**AI Answer**
> No. A failure of the link between the Front Camera ECU and the Ethernet switch does not necessarily affect communication between the Front Radar ECU and the Central Computing Unit, provided that the switch and the Radar's communication path remain operational.

4. What information would you need to determine the actual impact?

**Original Answer**
>I need to know whether the Front Zonal Controller is still working properly or not.

**AI Answer**
> I would need to check whether the Front Zonal Controller and its Ethernet switch are operating normally, identify the failed port or link, and verify the communication paths between the remaining devices. I would also need to know whether any redundant communication paths are available.

### Exercise 3: Physical vs. Logical Connectivity

Assume the Front Camera ECU and Diagnostic Gateway are connected to the same Ethernet switch.

However:

- Front Camera ECU belongs to VLAN 10.
- Diagnostic Gateway belongs to VLAN 20.

Questions:

1. Are the two devices physically connected to the same network infrastructure?

**Original Answer**
> No, they are separated by swich and belong to diffrent networks.

**AI Answer**
> Yes. Both devices are physically connected to the same Ethernet switch and share the same physical network infrastructure. However, they belong to different VLANs, which provide logical network separation.

2. Can they automatically communicate at Layer 2?

**Original Answer**
> No, they can't.

**AI Answer**
> No. Devices belonging to different VLANs cannot communicate directly through normal Layer 2 switching because each VLAN represents a separate broadcast domain.

3. What network configuration or device functionality might be required for communication between them?

**Original Answer**
> Diffrent networks forwording messges belong to IP layer 3 responsibilitis, so a device like router with routing functionality is required.

**AI Answer**
> Inter-VLAN communication requires Layer 3 routing functionality. This can be provided by a router or a Layer 3 switch. Appropriate routing and access control policies must also be configured to allow only authorized communication between the two VLANs.

4. Why might an OEM separate these devices into different VLANs?

**Original Answer**
> Because, these devices might belong to diffrent function domains and don't need to take communication directly.

**AI Answer**
> An OEM may separate these devices into different VLANs to improve network segmentation, enhance cybersecurity, reduce unnecessary traffic, and control communication between different types of devices. This helps prevent unauthorized access and limits the potential impact of network failures or security incidents.

### Exercise 4: Engineering Design Discussion

You are responsible for designing the network architecture of a new vehicle platform.

The vehicle includes:

- Four cameras.
- Five radar sensors.
- One central computing platform.
- Two zonal controllers.
- One IVI system.
- Multiple CAN-based ECUs.

Discuss:

1. Which devices should connect through Ethernet?

**Original Answer**
> - One central computing platform.
> - Two zonal controllers.

**AI Answer**
> - The Central Computing Platform.
> - Both Zonal Controllers.
> - Cameras and radar sensors that require high-bandwidth data transmission.
> - The IVI System, depending on the vehicle's network architecture.
> These devices can communicate through the Automotive Ethernet network, while conventional ECUs may continue using CAN or CAN FD.

2. Where should Ethernet switches be placed?

**Original Answer**
> Two zonal controllers.

**AI Answer**
> Ethernet switches should primarily be integrated into the two Zonal Controllers to aggregate local network connections. Additional switches may be placed near the Central Computing Platform if required by the network topology and bandwidth requirements.

3. Would you use one central switch or multiple distributed switches?

**Original Answer**
> multiple distributed switches

**AI Answer**
> I would prefer multiple distributed Ethernet switches integrated into the Zonal Controllers. This approach reduces wiring complexity, supports local device aggregation, and provides better scalability for a Zonal Architecture.

4. What factors influence your decision?

**Original Answer**
> The requirements of bandwidth, lantency and redundency are the main factors influence my decision.

**AI Answer**
> The main factors influencing my decision include bandwidth, latency, network redundancy, reliability, scalability, wiring complexity, cost, and cybersecurity requirements.

5. How would you handle network redundancy?

**Original Answer**
> In order to avoid single point error, I will set back-up to crucial devices such as central computing platform. when it failed, the system would switch to the back-up and won't let the whole vheicle system stop.

**AI Answer**
> To avoid single points of failure, I would consider both computing redundancy and network redundancy for critical systems.
> - Provide backup computing resources for critical functions where required.
> - Design redundant Ethernet communication paths for critical network connections.
> - Avoid common points of failure, such as shared switches or power supplies.
> - Implement fault detection and automatic failover mechanisms.
> - Define acceptable failover times based on the safety and availability requirements of each function.
> This approach helps maintain critical vehicle functions even when certain components or communication links fail.

6. How would you separate diagnostic traffic from other vehicle traffic?

**Original Answer**
> - If other vehicle traffic is not belong to the same domain that diagnostic traffic belongs to, I will separated the two traffic by assigning to different VLANs.
> - If diagnostic traffic and other vehicle traffic are both belong to the same domain, then I will calculated the necessary bandwidth for concurrency communiction carfully and make sure enough bandwith network arcitechture is implemented in advance. Also, in some spacial case such as OTA, there might need exclusive bandwidth to diagnostic traffic, then I will stop other vehicle traffic during OTA by diagnostic command.

**AI Answer**
> - I would use VLANs and appropriate access control policies to separate diagnostic traffic from other types of vehicle traffic based on network segmentation and cybersecurity requirements.
> - I would carefully calculate the required bandwidth and ensure sufficient network capacity for concurrent communication.
> - I would also use QoS and traffic shaping to manage different traffic priorities. For example, during OTA updates, the download traffic could be rate-limited to ensure that critical vehicle communication and diagnostic services continue to operate properly.
> - Diagnostic communication should remain available when required, without unnecessarily interrupting other vehicle functions.

There is no single correct answer. Your design should be justified by technical requirements and engineering trade-offs.

---

## 12. Troubleshooting Scenarios

### Scenario 1: ECU Cannot Communicate

An ECU is powered on, but another ECU cannot communicate with it over Ethernet.

Possible investigation steps:

1. Check ECU power and operating status.
2. Check Ethernet link status.
3. Verify cable and connector condition.
4. Check switch port configuration.
5. Check VLAN membership.
6. Check MAC address learning.
7. Check IP address and subnet configuration.
8. Check routing and gateway configuration if communication crosses IP networks.
9. Capture packets using Wireshark if possible.

Do not immediately assume that the problem is caused by the IP layer.

A physical link or VLAN configuration problem may prevent communication before IP processing is reached.

### Scenario 2: Communication Works Within a Zone but Fails Across Zones

Possible causes include:

- Incorrect VLAN configuration.
- Missing Layer 3 routing.
- Incorrect subnet configuration.
- Gateway configuration errors.
- Firewall or access-control policies.
- Backbone link failure.

The investigation should start by determining whether the two devices belong to the same Layer 2 network and whether an IP routing function is required.

### Scenario 3: Network Performance Degrades

Possible causes include:

- Insufficient link bandwidth.
- High traffic utilization.
- Excessive broadcast or multicast traffic.
- Switch queue congestion.
- Incorrect traffic prioritization.
- Too many network hops.
- Application-level processing delays.

A useful investigation should combine network topology analysis, traffic capture, and switch statistics.

---

## 13. Key Takeaways

1. Automotive network architecture describes how vehicle ECUs, controllers, and computing platforms are organized.
2. Physical topology describes actual device connections, while logical topology describes communication relationships.
3. Distributed Architecture organizes functions across independent ECUs.
4. Domain Architecture groups ECUs according to vehicle functions.
5. Zonal Architecture organizes connectivity according to physical vehicle locations.
6. Centralized Computing Architecture consolidates selected software functions onto powerful computing platforms.
7. Zonal and centralized architectures are complementary rather than mutually exclusive.
8. Ethernet switches forward frames, while gateways may connect different networks and perform routing or protocol conversion.
9. Modern vehicles generally combine Automotive Ethernet with CAN, CAN FD, LIN, and other communication technologies.
10. Bandwidth, latency, reliability, wiring complexity, scalability, and cybersecurity all influence network architecture decisions.
11. DoIP is an application-layer diagnostic protocol that operates over IP-based vehicle networks; it does not define the physical vehicle network topology.

---

## 14. Review Questions

Try answering these questions without referring to the lesson.

1. What is the difference between physical topology and logical topology?
2. What are the main differences between Domain Architecture and Zonal Architecture?
3. Why is Zonal Architecture useful for reducing wiring complexity?
4. Does Zonal Architecture mean that all vehicle functions execute inside Zonal Controllers?
5. What is the difference between an Ethernet switch and an IP gateway?
6. Why can two ECUs connected to the same Ethernet switch still be unable to communicate?
7. Why do modern vehicles use both CAN and Automotive Ethernet?
8. What are the main engineering challenges of a centralized automotive network?
9. Why does a high-bandwidth network not necessarily guarantee low latency?
10. How does DoIP fit into a modern automotive network architecture?

---

## 15. Further Reading

The following sources are recommended for deeper study.

### Automotive Ethernet

- [OPEN Alliance](https://www.opensig.org/) — Automotive Ethernet specifications, test specifications, and technical working groups.
- [Vector Automotive Ethernet](https://www.vector.com/) — Automotive Ethernet training and engineering solutions.

### Ethernet and Network Standards

- [IEEE 802.1 Working Group](https://www.ieee802.org/1/) — Bridging, VLAN, and TSN-related standards.
- [IEEE 802.3 Working Group](https://www.ieee802.org/3/) — Ethernet physical and data link technologies.

### Automotive Software Architecture

- [AUTOSAR](https://www.autosar.org/) — Automotive software architecture specifications.

### Network Analysis

- [Wireshark](https://www.wireshark.org/) — Network protocol analyzer and packet inspection tool.

### Recommended Topics for Further Study

- IEEE 802.1Q — VLAN and Bridging.
- Ethernet MAC Learning and Forwarding.
- Automotive Ethernet Switch Architecture.
- Automotive Ethernet TSN.
- AUTOSAR Ethernet Interface and Ethernet Switch Driver.
- Automotive Ethernet Gateway Architecture.

---

## 16. Scope and Technical Notes

This lesson provides a conceptual introduction to automotive network architecture.

The diagrams are illustrative engineering examples, not mandatory OEM architectures or normative ISO/IEEE designs.

Actual vehicle implementations differ in:

- Network topology.
- Switch placement.
- VLAN configuration.
- Routing architecture.
- Redundancy mechanisms.
- ECU allocation.
- Communication technologies.

When applying these concepts to a real vehicle project, always refer to the applicable OEM network architecture specifications, hardware documentation, and communication requirements.

**End of Lesson 1**