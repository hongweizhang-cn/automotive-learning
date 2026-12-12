# Lesson 3: VLAN and Network Segmentation

## 1. Learning Objectives

After completing this lesson, you should be able to:

- Understand the purpose of VLANs in Ethernet networks.
- Explain how VLANs provide logical network segmentation.
- Understand IEEE 802.1Q VLAN tagging.
- Distinguish between Access Ports and Trunk Ports.
- Understand how VLANs work across multiple Ethernet switches.
- Explain the relationship between VLANs and IP subnets.
- Understand how VLANs help manage automotive network traffic.
- Recognize the limitations of VLAN-based network isolation.

---

## 2. Why Do We Need VLANs?

In a traditional Ethernet network, devices connected to the same Layer 2 network can generally communicate with each other through Ethernet switching.

Broadcast frames are also forwarded within the same broadcast domain.

As automotive E/E architectures evolve, a vehicle may contain many Ethernet-connected devices, including:

- ADAS ECUs
- Camera ECUs
- Radar ECUs
- Infotainment Systems
- Instrument Clusters
- Domain Controllers
- Zonal Controllers
- Central Computing Platforms
- Diagnostic Gateways

If all these devices share one large Layer 2 network, several problems may arise.

### 2.1 Large Broadcast Domain

Broadcast frames are forwarded to all eligible ports within the same VLAN.

As the number of connected devices increases, unnecessary broadcast traffic may consume network resources.

### 2.2 Network Management Complexity

Different vehicle functions may have different communication requirements.

For example:

- ADAS communication may have strict latency and bandwidth requirements.
- Infotainment communication may generate large amounts of data.
- Diagnostic communication may need controlled access to multiple ECUs.
- Vehicle management communication may require specific access permissions.

Managing all these communication flows in one flat network can become difficult.

### 2.3 Security and Access Control

Not every ECU should communicate freely with every other ECU.

For example, an Infotainment System should not automatically have unrestricted access to safety-related vehicle control networks.

Logical network segmentation can help restrict unnecessary communication paths.

### 2.4 VLAN as a Solution

A Virtual Local Area Network (VLAN) allows a physical Ethernet network to be divided into multiple logical Layer 2 networks.

Devices connected to the same physical switch can belong to different VLANs.

Each VLAN represents a separate Layer 2 broadcast domain.

For example:

```text
                    Ethernet Switch
                   +----------------+
                   |                |
                   |                |
             +-----+-----+    +-----+-----+
             |           |    |           |
          VLAN 10      VLAN 10 VLAN 20   VLAN 20
             |           |    |           |
          ADAS ECU    Camera  IVI ECU   Cluster
                       ECU
```

In this example:

- ADAS ECU and Camera ECU belong to VLAN 10.
- IVI ECU and Instrument Cluster belong to VLAN 20.
- Broadcast traffic in VLAN 10 does not directly propagate into VLAN 20.
- Communication between VLANs requires Layer 3 routing or another explicitly configured communication mechanism.

The physical network infrastructure is shared, but the logical networks are separated.

---

## 3. VLAN Fundamentals

### 3.1 What Is a VLAN?

A VLAN is a logical Layer 2 network defined within an Ethernet switching infrastructure.

Each VLAN has a VLAN Identifier (VID).

For example:

| VLAN ID | Network Purpose | Connected Devices |
|---|---|---|
| VLAN 10 | ADAS Network | ADAS ECU, Camera ECUs |
| VLAN 20 | Infotainment Network | IVI, Media Systems |
| VLAN 30 | Vehicle Control Network | Selected Vehicle Controllers |
| VLAN 40 | Diagnostics Network | Diagnostic Gateway, Diagnostic Devices |

These VLAN IDs are illustrative. Actual vehicle VLAN assignments depend on the OEM's network architecture.

A switch uses VLAN information to determine which Layer 2 network a frame belongs to.

**Important:**

VLANs are logical network segments. They are not necessarily associated with separate physical switches.

One physical Ethernet switch can support multiple VLANs.

Multiple Ethernet switches can also participate in the same VLAN.

### 3.2 VLAN as a Broadcast Domain

One of the most important properties of a VLAN is that it defines a separate Layer 2 broadcast domain.

Consider the following example:

```text
                   Ethernet Switch
                  +------------------+
                  |                  |
                  |                  |
              VLAN 10              VLAN 20
                  |                  |
             +----+----+        +----+----+
             |         |        |         |
          ECU A      ECU B    ECU C     ECU D
```

When ECU A sends a broadcast frame:

- ECU B can receive the frame.
- ECU C and ECU D do not receive it through normal VLAN forwarding.

When ECU C sends a broadcast frame:

- ECU D can receive the frame.
- ECU A and ECU B do not receive it through normal VLAN forwarding.

This is because VLAN 10 and VLAN 20 are separate broadcast domains.

The same principle applies to unknown unicast flooding: flooding is restricted to eligible ports within the relevant VLAN.

---

## 4. IEEE 802.1Q VLAN Tagging

### 4.1 Why Do We Need VLAN Tags?

When multiple VLANs share the same physical Ethernet link, the switch needs a way to identify which VLAN each Ethernet frame belongs to.

IEEE 802.1Q defines a VLAN tagging mechanism.

A VLAN-aware switch can insert a VLAN tag into an Ethernet frame when forwarding it through a VLAN-aware link.

The VLAN tag contains the VLAN Identifier and other control information.

### 4.2 Ethernet Frame with an 802.1Q Tag

A standard Ethernet frame has the following basic structure:

```text
+----------------+----------------+----------------+
| Destination MAC| Source MAC     | EtherType      |
| 6 Bytes        | 6 Bytes        | 2 Bytes        |
+----------------+----------------+----------------+
| Payload                                          |
|                                                  |
+--------------------------------------------------+
| FCS                                              |
| 4 Bytes                                          |
+--------------------------------------------------+
```

An 802.1Q-tagged Ethernet frame has an additional 4-byte VLAN tag:

```text
+----------------+----------------+----------------+
| Destination MAC| Source MAC     | TPID           |
| 6 Bytes        | 6 Bytes        | 2 Bytes        |
+----------------+----------------+----------------+
| TCI            | EtherType      |
| 2 Bytes        | 2 Bytes        |
+----------------+----------------+----------------+
| Payload                                          |
|                                                  |
+--------------------------------------------------+
| FCS                                              |
| 4 Bytes                                          |
+--------------------------------------------------+
```

The VLAN tag is inserted between the Source MAC Address and the original EtherType/Length field.

The two main fields are:

- TPID (Tag Protocol Identifier): Identifies the VLAN-tagged frame format. The commonly used 802.1Q TPID is `0x8100`.
- TCI (Tag Control Information): Contains VLAN-related control information.

The 4-byte VLAN tag consists of:

| Field | Size | Description |
|---|---:|---|
| TPID | 16 bits | Identifies the VLAN tag format |
| PCP | 3 bits | Priority Code Point |
| DEI | 1 bit | Drop Eligible Indicator |
| VID | 12 bits | VLAN Identifier |

The TCI field is divided into PCP, DEI, and VID.

### 4.3 VLAN Identifier (VID)

The VLAN Identifier is 12 bits long.

Therefore, it provides 4096 possible values.

However:

- VID 0 is reserved for priority-tagged frames.
- VID 4095 is reserved.
- VLAN IDs 1–4094 are available for normal VLAN identification.

For example:

```text
VLAN ID = 10
```

A switch receiving a tagged frame with VID 10 can identify it as belonging to VLAN 10, subject to its VLAN configuration and filtering rules.

### 4.4 Priority Code Point (PCP)

The PCP field contains 3 bits and provides eight possible priority values (0–7).

It is used to indicate the traffic priority of an Ethernet frame.

For example, a vehicle network might assign higher priority to certain time-sensitive communication flows than to less critical traffic.

An illustrative priority assignment:

| PCP | Example Traffic Category |
|---|---|
| 0 | Best Effort |
| 1 | Background |
| 2 | General Data |
| 3 | Diagnostic Traffic |
| 4 | Control-Related Traffic |
| 5 | Video or Sensor Traffic |
| 6 | High-Priority Traffic |
| 7 | Highest-Priority Traffic |

This table is only an example. Actual PCP assignments depend on the network configuration and QoS policy.

**Important:**

PCP provides priority information, but it does not independently guarantee low latency or deterministic communication.

The switch must also support appropriate QoS classification, queueing, and scheduling mechanisms.

---

## 5. Access Ports and Trunk Ports

VLAN-aware Ethernet switches commonly use two important port concepts: Access Ports and Trunk Ports.

These concepts describe how VLAN traffic is handled on switch ports.

### 5.1 Access Port

An Access Port is typically assigned to one VLAN.

It is commonly used to connect an endpoint device that sends and receives untagged Ethernet frames.

For example:

```text
                  Ethernet Switch
                 +----------------+
                 |                |
                 |                |
              Port 1           Port 2
             Access Port      Access Port
              VLAN 10          VLAN 20
                 |                |
              ADAS ECU          IVI ECU
```

The switch associates frames received on Port 1 with VLAN 10.

Similarly, frames received on Port 2 are associated with VLAN 20.

When forwarding frames to these endpoint devices, the switch normally removes the VLAN tag if the port is configured to send untagged traffic.

**Key characteristics:**

- Usually associated with one VLAN.
- Commonly used for endpoint devices.
- Endpoint devices do not necessarily need to understand VLAN tagging.
- The switch handles VLAN classification and tag insertion/removal as required.

### 5.2 Trunk Port

A Trunk Port can carry traffic belonging to multiple VLANs over one physical Ethernet link.

It is commonly used to connect two VLAN-aware switches.

For example:

```text
       Ethernet Switch A             Ethernet Switch B
      +----------------+             +----------------+
      |                |             |                |
      | VLAN 10        |             | VLAN 10        |
      | VLAN 20        |             | VLAN 20        |
      |                |             |                |
      +-------+--------+             +--------+-------+
              |                               |
              +========== Trunk ==============+
                  VLAN 10 and VLAN 20
```

The trunk link carries tagged frames belonging to VLAN 10 and VLAN 20.

Switch B uses the VLAN tag to identify the logical network to which each frame belongs.

**Key characteristics:**

- Can carry multiple VLANs.
- Commonly used between switches.
- Usually uses IEEE 802.1Q tagging.
- Requires compatible VLAN configuration on both ends.

### 5.3 Access Port vs. Trunk Port

| Feature | Access Port | Trunk Port |
|---|---|---|
| Typical VLAN assignment | One VLAN | Multiple VLANs |
| Typical connection | Endpoint ECU | Switch-to-switch |
| VLAN tagging | Usually sends/receives untagged frames | Usually carries tagged frames |
| VLAN awareness at endpoint | Not normally required | Required if the endpoint must process multiple VLANs |
| Main purpose | Connect an endpoint to a VLAN | Carry multiple VLANs over one link |

These are common configuration models. Actual switch implementations may provide additional port modes and VLAN handling options.

---

## 6. VLANs Across Multiple Ethernet Switches

VLANs are not limited to a single physical switch.

Multiple switches can participate in the same logical VLAN through appropriately configured links.

Consider this example:

```text
                   Central Ethernet Switch
                         |
                    Trunk Link
                         |
              +--------------------+
              |                    |
        Front Zonal Switch    Rear Zonal Switch
              |                    |
          +---+---+            +---+---+
          |       |            |       |
        Camera  ADAS         Camera  Body
        ECU     ECU          ECU     ECU
```

Assume:

- Front Camera ECU belongs to VLAN 10.
- Front ADAS ECU belongs to VLAN 10.
- Rear Camera ECU belongs to VLAN 10.
- Body ECU belongs to VLAN 20.

VLAN 10 can extend across multiple switches if the relevant inter-switch links carry VLAN 10.

This allows devices connected to different physical switches to participate in the same logical Layer 2 network.

However, this does not mean that all devices connected to the same physical switch must belong to the same VLAN.

### 6.1 VLAN Configuration Must Be Consistent

For communication across multiple switches, the VLAN configuration must be compatible throughout the communication path.

For example:

- VLAN 10 must exist on the relevant switches.
- Inter-switch links must allow VLAN 10.
- The receiving switch must forward VLAN 10 traffic to the correct endpoint port.
- VLAN filtering must not block the required traffic.

An incorrect VLAN configuration can prevent communication even when all physical Ethernet links are working normally.

---

## 7. Relationship Between VLAN and IP Subnet

VLAN and IP Subnet are closely related, but they are not the same thing.

This distinction is important when designing automotive Ethernet networks.

### 7.1 VLAN Operates at Layer 2

VLAN is an Ethernet Layer 2 mechanism.

It determines which logical Ethernet network a frame belongs to.

Its main functions include:

- Layer 2 network segmentation.
- Broadcast domain separation.
- Traffic isolation at the switching level.

### 7.2 IP Subnet Operates at Layer 3

An IP subnet defines a logical range of IP addresses.

For example:

```text
192.168.10.0/24
```

This subnet includes addresses from:

```text
192.168.10.1
to
192.168.10.254
```

Its main functions include:

- IP address organization.
- IP network identification.
- Determining whether an IP destination is local or remote.
- Supporting Layer 3 routing decisions.

### 7.3 How Are They Related?

A common network design is to associate one IP subnet with one VLAN.

For example:

| VLAN | IP Subnet | Network Purpose |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | ADAS Network |
| VLAN 20 | 192.168.20.0/24 | Infotainment Network |
| VLAN 30 | 192.168.30.0/24 | Diagnostics Network |

This makes network management easier.

However, VLAN and IP subnet are not inherently identical concepts.

They belong to different protocol layers and serve different purposes.

### 7.4 Communication Between Different VLANs

Consider:

```text
VLAN 10                         VLAN 20
192.168.10.0/24                 192.168.20.0/24

+----------+                    +----------+
| ADAS ECU |                    | IVI ECU  |
+----------+                    +----------+
      |                               |
      +------------+  +---------------+
                   |  |
              Layer 3 Router
              or L3 Switch
```

ADAS ECU and IVI ECU belong to different VLANs and IP subnets.

They cannot communicate directly through ordinary Layer 2 switching.

If communication is required, a Layer 3 routing function is needed.

The router or Layer 3 switch can:

1. Receive the Ethernet frame from VLAN 10.
2. Process the IP packet.
3. Determine the destination IP network.
4. Forward the packet into VLAN 20 using a new Ethernet frame.

Routing policies and access control rules can determine whether the communication is permitted.

In automotive networks, this routing function may be implemented in a central gateway, domain controller, or another network device.

**Important:**

A Layer 2 Ethernet switch does not automatically route traffic between VLANs.

---

## 8. VLAN Applications in Automotive Ethernet

VLANs can help organize and isolate different types of vehicle network traffic.

### 8.1 Functional Network Segmentation

A vehicle network may use different VLANs for different functional areas.

For example:

| VLAN | Network Segment | Example Devices |
|---|---|---|
| VLAN 10 | ADAS | ADAS ECU, Camera ECUs |
| VLAN 20 | Infotainment | IVI, Media Systems |
| VLAN 30 | Vehicle Control | Selected Vehicle Controllers |
| VLAN 40 | Diagnostics | Diagnostic Gateway |

This is only an illustrative architecture.

Actual VLAN assignments depend on the OEM's system design, communication requirements, and security architecture.

### 8.2 Diagnostic Traffic Isolation

Diagnostic communication may need to reach multiple ECUs across different network segments.

For example, an external Diagnostic Tester may communicate with a Diagnostic Gateway using DoIP.

The gateway may then route diagnostic requests to target ECUs in other vehicle network segments.

VLANs can help control where diagnostic traffic is allowed to enter and which network segments can carry it.

However, VLAN configuration alone does not implement diagnostic routing.

The gateway must provide the required routing and protocol handling functions.

### 8.3 Traffic Management

Different vehicle communication flows may have different performance requirements.

For example:

- Camera data may require substantial bandwidth.
- Control-related communication may require predictable latency.
- Diagnostic communication may generate temporary traffic bursts.
- Infotainment traffic may generate high data volumes.

VLANs can separate traffic into logical network segments.

The PCP field in the 802.1Q tag can also carry priority information.

Combined with QoS scheduling, VLAN tagging can help switches manage different traffic classes.

### 8.4 Cybersecurity and Network Isolation

VLANs can reduce unnecessary communication between network segments.

For example, an Infotainment ECU does not automatically receive broadcast traffic from an ADAS VLAN.

However, VLANs should not be treated as a complete cybersecurity solution.

Important considerations include:

- Inter-VLAN routing policies.
- Access Control Lists (ACLs).
- Gateway filtering.
- Firewall functions.
- ECU authentication and authorization.
- Secure communication mechanisms.
- Protection against VLAN configuration errors and attacks.

A properly configured VLAN provides logical separation, but additional security controls are needed to enforce communication policies.

---

## 9. Important Design Considerations

When designing VLANs for automotive Ethernet networks, several factors should be considered.

### 9.1 VLAN Assignment Strategy

VLANs should be assigned according to actual communication and isolation requirements.

Avoid creating unnecessary VLANs without a clear architectural purpose.

### 9.2 Broadcast and Multicast Traffic

VLANs define separate broadcast domains.

Broadcast traffic is normally restricted to its VLAN.

Multicast traffic is also handled within VLAN-specific forwarding contexts, subject to multicast forwarding configuration.

VLAN segmentation can therefore help limit the scope of unnecessary network traffic.

### 9.3 QoS and Priority

VLAN tagging provides the PCP field for traffic priority marking.

However, priority marking alone does not guarantee that high-priority traffic will always meet its latency requirements.

The switch must support appropriate queueing and scheduling behavior.

### 9.4 Inter-VLAN Routing

Some vehicle functions may need to communicate across VLAN boundaries.

The network architecture must define:

- Which devices are allowed to communicate.
- Which routing devices handle the traffic.
- Which protocols and services are permitted.
- Whether filtering or security inspection is required.

### 9.5 Configuration and Troubleshooting

Incorrect VLAN configuration can cause communication failures even when the physical Ethernet link is operational.

During development and testing, engineers should verify:

- VLAN membership of each switch port.
- Access and trunk port configuration.
- Allowed VLANs on trunk links.
- VLAN tags in captured Ethernet frames.
- IP address and subnet configuration.
- Inter-VLAN routing rules.

---

## 10. Troubleshooting Examples

### Case 1: Two ECUs Cannot Communicate Despite Having Valid Ethernet Links

Possible causes:

- The ECUs belong to different VLANs.
- The trunk link does not allow the required VLAN.
- VLAN membership is incorrectly configured.
- IP subnet configuration is inconsistent.
- Inter-VLAN routing is missing or blocked.

Recommended checks:

1. Verify physical link status.
2. Check VLAN membership on both switch ports.
3. Inspect VLAN tags using a packet analyzer.
4. Verify IP addresses and subnet masks.
5. Check routing and filtering configuration if the ECUs belong to different VLANs.

### Case 2: Broadcast Traffic Is Not Received by an ECU

Possible causes:

- The ECU belongs to a different VLAN.
- The switch port has an incorrect VLAN assignment.
- The trunk link does not carry the required VLAN.
- VLAN filtering blocks the frame.

Recommended checks:

1. Verify the source and destination VLANs.
2. Check the VLAN configuration of the ingress and egress ports.
3. Inspect the frame's VLAN tag.
4. Check whether the relevant trunk links allow the VLAN.

### Case 3: Diagnostic Communication Fails Across VLANs

Possible causes:

- The Diagnostic Gateway is not connected to the required VLAN.
- Inter-VLAN routing is missing.
- Gateway routing configuration is incorrect.
- Firewall or ACL rules block the diagnostic traffic.
- IP addressing or routing configuration is incorrect.

Recommended checks:

1. Verify the Diagnostic Gateway's network interfaces.
2. Check VLAN membership and IP configuration.
3. Verify routing between the relevant network segments.
4. Inspect diagnostic traffic using Wireshark or another Ethernet analyzer.
5. Check gateway filtering and diagnostic routing configuration.

---

## 11. Practical Exercises

### Exercise 1: Understanding VLAN Segmentation

Assume an Ethernet switch connects four ECUs:

| ECU | Port | VLAN |
|---|---|---|
| ECU A | Port 1 | VLAN 10 |
| ECU B | Port 2 | VLAN 10 |
| ECU C | Port 3 | VLAN 20 |
| ECU D | Port 4 | VLAN 20 |

Questions:

1. If ECU A sends a broadcast frame, which ECUs should receive it?
2. Can ECU A communicate directly with ECU C through ordinary Layer 2 switching?
3. What happens if ECU C sends a broadcast frame?
4. What is the main benefit of dividing these ECUs into two VLANs?

### Exercise 2: Understanding 802.1Q VLAN Tagging

An Ethernet frame contains an 802.1Q VLAN tag.

Questions:

1. What is the purpose of the TPID field?
2. How many bits are used for the VLAN Identifier?
3. What is the valid range of normal VLAN IDs?
4. What is the purpose of the PCP field?
5. Does setting a high PCP value automatically guarantee low latency?

### Exercise 3: Access Port vs. Trunk Port

Consider two Ethernet switches connected through one Ethernet link.

Both switches have devices belonging to VLAN 10 and VLAN 20.

Questions:

1. Why is a Trunk Port useful for connecting the two switches?
2. What information does the VLAN tag provide?
3. What could happen if VLAN 20 is not allowed on the trunk link?
4. Can an ordinary endpoint ECU connect to an Access Port without supporting 802.1Q VLAN tagging?

### Exercise 4: VLAN vs. IP Subnet

Assume:

```text
ECU A:
VLAN 10
IP: 192.168.10.10/24

ECU B:
VLAN 10
IP: 192.168.10.20/24

ECU C:
VLAN 20
IP: 192.168.20.10/24
```

Questions:

1. Can ECU A and ECU B communicate through Layer 2 switching?
2. Can ECU A directly communicate with ECU C through ordinary Layer 2 switching?
3. What network function is required for communication between ECU A and ECU C?
4. Are VLAN and IP subnet the same concept?

### Exercise 5: Automotive VLAN Architecture Design

You are designing the network architecture for a vehicle containing:

- ADAS ECU
- Front Camera ECU
- Rear Camera ECU
- IVI ECU
- Instrument Cluster ECU
- Diagnostic Gateway
- Central Computing Platform

Propose a VLAN architecture for these devices.

Discuss:

1. How would you group the devices into VLANs?
2. Which devices may need to communicate across VLAN boundaries?
3. Where should inter-VLAN routing be implemented?
4. How could VLANs help isolate diagnostic and infotainment traffic?
5. What additional security mechanisms would be required?
6. How could QoS and PCP help manage traffic with different priorities?

---

## 12. Key Takeaways

- VLANs divide a physical Ethernet infrastructure into multiple logical Layer 2 networks.
- Each VLAN represents a separate Layer 2 broadcast domain.
- VLANs help reduce unnecessary broadcast traffic and simplify network segmentation.
- IEEE 802.1Q defines VLAN tagging for Ethernet frames.
- The VLAN Identifier (VID) is 12 bits long.
- The Priority Code Point (PCP) field provides 3-bit priority information.
- Access Ports commonly connect endpoint devices to one VLAN.
- Trunk Ports carry traffic from multiple VLANs over one physical link.
- VLANs can extend across multiple Ethernet switches.
- VLANs and IP subnets operate at different protocol layers and are not identical concepts.
- Communication between different VLANs requires Layer 3 routing or another explicitly configured communication mechanism.
- VLANs support network isolation but do not provide complete cybersecurity protection.
- VLAN, QoS, and TSN address different network design requirements and can work together.

---

## 13. Review Questions

Before moving to the next lesson, make sure you can explain:

1. Why are VLANs needed in automotive Ethernet networks?
2. What is the relationship between VLANs and broadcast domains?
3. How does IEEE 802.1Q identify VLAN membership?
4. What is the difference between Access Ports and Trunk Ports?
5. How can the same VLAN extend across multiple Ethernet switches?
6. What is the difference between a VLAN and an IP subnet?
7. Why is a Layer 3 routing function needed for inter-VLAN communication?
8. Why are VLANs not sufficient as a complete cybersecurity solution?
9. How can VLAN tagging and QoS work together?
10. How could VLANs be used in a Zonal Architecture?

---

## 14. Further Reading

- IEEE 802.1Q – Bridges and Bridged Networks.
- IEEE 802.1p – Traffic Class Expediting and Dynamic Multicast Filtering (historical work incorporated into IEEE 802.1Q).
- IEEE 802.1D – MAC Bridges (historical bridging standard, with functionality incorporated into later IEEE 802.1 standards).
- IEEE 802.1X – Port-Based Network Access Control.
- IEEE 802.1AS – Timing and Synchronization for Time-Sensitive Applications.
- AUTOSAR specifications related to Ethernet communication and network management.

---

## 15. Scope Notes

This lesson focuses on fundamental VLAN concepts and their application in automotive Ethernet networks.

Actual automotive network implementations may differ in:

- VLAN assignment strategies.
- Switch port configuration models.
- VLAN-aware endpoint capabilities.
- Inter-VLAN routing architecture.
- QoS policies and PCP mapping.
- Security architecture and access control.

The examples in this lesson are illustrative rather than a description of a specific OEM vehicle network.