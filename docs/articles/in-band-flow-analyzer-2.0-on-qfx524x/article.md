# In-Band Flow Analyzer 2.0 on QFX524x

**Sarath Gonugunta - 2026-12-15**

## Introduction

The article covers In-Band Flow Analyzer (IFA) 2.0 on the QFX524x. These are Broadcom Tomahawk 5-based switches running Junos OS Evolved, with support starting from release 25.2X100-D20. Also, article talks about how IFA compared to RPM and SNMP followed by IFA modes, design considerations, interoperability and lab observations. 

## Per-hop visibility into latency, congestion, and queue behavior in modern IP and EVPN-VXLAN fabrics

Modern data center networks are extraordinarily fast. But in AI/ML, high-performance computing, storage, and other latency-sensitive environments, simply knowing that the network is "fast" is no longer enough.

When an application experiences a performance issue, operators increasingly need answers to much more specific questions:

- Which switch contributed the latency?
- Which queue experienced congestion?
- Did the packet encounter a microburst?
- Was the delay isolated to one hop or distributed across the path?
- Did the affected application traffic experience the condition being reported?

Traditional tools remain invaluable, but they do not always provide this packet-level, hop-by-hop context. In-Band Flow Analyzer (IFA) 2.0 fills that visibility gap by collecting telemetry directly from the forwarding path as traffic traverses the network.

The implementation discussed here focuses on the Broadcom Tomahawk 5-based QFX524x platforms running Junos OS Evolved, with support starting from 25.2X100-D20 release. 

## Why another telemetry technology?

Consider a simple three-switch fabric:

> **Host A -> Leaf -> Spine -> Leaf -> Host B**

An application reports elevated latency.

An active monitoring mechanism can tell us that the path became slower. Interface telemetry might show that a queue on the spine was busy. SNMP might show interface counters increasing. But identifying the switch that contributed to latency is important. 

IFA is designed to follow the forwarding path and associate telemetry information with the packet as it crosses individual devices. Instead of only asking "How healthy is this switch?" or "How long did the path take?", the operator now can validate the flow at each hop which contributes to the fundamental value proposition of IFA. 

## IFA compared with traditional monitoring

IFA should not be viewed as a replacement for RPM, SNMP, streaming telemetry, or other network observability mechanisms. Each answers a different operational question.

### RPM: Is the path performing correctly?

Real-Time Performance Monitoring (RPM) is an active measurement technique. It generates probe traffic between defined endpoints and measures characteristics such as latency and jitter which is ideal for SLA monitoring and path validation.

The limitation for detailed fabric troubleshooting is that the probe itself is being measured. A probe could potentially experience a different ECMP decision, forwarding path, or queue from the application traffic of interest. RPM also fundamentally provides an end-to-end measurement rather than attributing latency to every intermediate switch. 

### SNMP and streaming telemetry: Is the device healthy?

Device telemetry is excellent for tracking:

- interface utilization,
- drops,
- queue occupancy,
- ECN/PFC behavior,
- buffer utilization,
- and long-term trends.

But these measurements describe the state of individual devices. Correlating several independent telemetry streams back to one application flow can be difficult. 

### IFA: What happened to this flow at each hop?
IFA addresses the gap between those models.

Telemetry accompanies the monitored traffic or a sampled copy of that traffic, allowing each participating switch to contribute information describing what happened locally. The result is a sequential view of the path rather than multiple disconnected device measurements. 

A useful way to think about the three techniques is:

- RPM measures the path.
- Streaming telemetry measures the devices.
- IFA measures the flow's experience through the devices.

## From "the fabric is slow" to "this hop caused the delay"

IFA 2.0 changes the troubleshooting question.

Without per-flow hop telemetry, an operator may know:

==Latency increased.==

Device telemetry might narrow that down further:

==One spine queue experienced elevated utilization.==

IFA can provide a much more direct correlation:

==**This sampled flow encountered increased residence time on this specific network hop, on this egress queue, while this congestion state was recorded.**==

That level of attribution is particularly valuable in dense AI fabrics and latency-sensitive environments where relatively short congestion events can materially affect distributed workloads.

IFA should therefore complement rather than replace existing telemetry. **RPM** remains useful for synthetic path and SLA measurement. **Streaming telemetry and SNMP** remain essential for continuous device and interface monitoring. **IFA** provides packet-oriented, hop-by-hop visibility when the objective is to determine where a particular flow experienced latency or congestion.

## How IFA 2.0 works

An IFA domain contains three functional roles:
1. Initiator
2. Transit
3. Terminator

The telemetry metadata moves through these roles as the IFA packet traverses the network. 

### Initiator

The initiator identifies traffic of interest, samples the flow, and begins the IFA operation.

Depending on the operating mode, it either:

- inserts IFA information into the live packet, or
- creates a sampled probe/clone that carries the IFA information.

A firewall filter can be used to identify the flow of interest, while an IFA profile defines parameters such as sampling behavior. 

### Transit
The transit device recognizes the IFA packet and appends its own metadata.

One useful operational characteristic on QFX is that a transit device does not require the same flow filter and flow-type configuration used at the initiator and terminator. This helps keep the configuration on intermediate spine devices relatively simple. 

### Terminator
The terminator identifies the IFA traffic and completes the measurement operation.

For live traffic, a copy of the original packet is created, and the IFA information is removed before the original traffic continues toward the destination. The telemetry-bearing information packet is then exported toward a collector. For QFX524x, the collected IFA information is exported through IPFIX PSAMP mirror encapsulation. 

### IFA packet journey

![IFA packet journey](images/ifa-packet-journey-dd007a.png)

Initiator identifies the flows and adds metadata, transit and terminator parses the IFA flows and then adds the metadata. So, as the packet traverses the network metadata is added to the packet. In the end, terminator encapsulates and forwards the packet to the collector. There is a difference in how the packet is treated and added metadata based on the configuration mode, which will be discussed in the next section.

## Live mode versus probe mode

IFA supports two important operational models, in-band/live mode and probe/clone mode.

### In-band/live mode

With live mode, the application packet itself carries IFA information. This provides telemetry directly on the packet being forwarded.

The IFA base header and metadata are inserted into the packet, and the in-band flag is set to 1. Transit switches append additional metadata as the packet progresses through the network. In in-band/live mode a 2-phase processing called EPRC (Egress Pipeline Recirculate) is used at terminator. During the first pass, EPRC copy the original packet is created, and the original packet is modified to remove the IFA header, IFA MD header and IFA MD stack and redirected to the egress port. EPRC copy is passed through the loopback port for second-pass processing. During the second pass, terminator metadata gets added to the EPRC copy and then the EPRC copy is mirror encapsulated using the IPFIX PSAMP and send to the collector. 

![in-band mode](images/in-band-mode-985b08.png)

### Probe/clone mode

Probe mode behaves differently.

The original traffic continues normally while the initiator creates a sampled copy. The copy becomes the IFA probe and accumulates metadata as it traverses the fabric. In this case, the IFA in-band flag is unset.

For IFA initiation in probe/clone mode, EPRC mechanism is used to create a probe/clone. During the first pass, EPRC copy of the original packet is created, and it is passed through the loopback port for second-pass processing. Original packet is redirected to the egress port. During the second pass, EPRC copy is redirected to the egress port where corresponding metadata will be collected and inserted. 

Also, for IFA termination, EPRC mechanism is used to terminate the IFA probes/clones. During the first pass, the IFA probe/clone packet is passed through the loopback port for second-pass processing. During second pass, metadata is collected and updated for the terminator node, and then the probe packet is mirror encapsulated using IPFIX PSAMP and sent to the collector. 

This is especially important for VXLAN because the QFX524x implementation supports IFA on VXLAN using **probe/clone mode rather than live mode.** 

![probe mode](images/probe-mode-de403d.png)

## What information does IFA actually collect?

The real power of IFA becomes apparent when examining the metadata stack.
A hop can contribute information including:

- Device ID
- IP TTL
- ingress hardware port
- egress hardware port
- egress port speed
- egress queue ID
- congestion indication
- receive timestamp
- residence time
- egress queue transmitted bytes
- current queue occupancy
- peak queue occupancy

### Residence time: the key latency metric

It is important not to confuse IFA residence time with conventional externally measured switch latency.

IFA's **Residence Time Nano Seconds** represents the packet's measured residence through the relevant forwarding processing represented by the hardware timestamps of that hop. It is the time difference the packet takes between ingress and egress of a switch

And because the same record also carries queue and congestion information, the operator can correlate the increased residence time with the conditions occurring at that hop.

## Why Tomahawk 5 changes the implementation

A particularly important architectural difference exists on the QFX524x platform.

Earlier IFA implementations based on older ASIC generations could rely on embedded firmware for operations such as telemetry handling and formatting. On Tomahawk 5, the IFA functionality described in these resources is implemented directly through ASIC hardware logic rather than an IFA firmware component.
 
This means the telemetry path does not depend on host CPU processing for the IFA data-plane operation.

But that architecture also has an important consequence that the QFX524x terminator does not construct a traditional templated IFA export using IFA firmware.

Instead, the complete IFA packet is mirror-encapsulated into **IPFIX PSAMP** and sent toward the collector. One IPFIX PSAMP packet is generated for each terminated IFA packet. 

## IFA for EVPN-VXLAN fabrics

IFA becomes particularly interesting in modern EVPN-VXLAN fabrics, where the packet visible to the underlay is encapsulated.

On QFX524x, VXLAN IFA operates on the outer packet.

The supplied design describes the packet after initiation as:

```plaintext
Outer Ethernet -> Outer IP -> IFA Header -> Outer L4 -> IFA Metadata -> VXLAN -> Inner packet
```
IFA initiation can therefore occur together with VXLAN encapsulation and termination together with VXLAN decapsulation. 

There are two significant implementation considerations.

- First, VXLAN supports probe/clone mode only on this implementation; in-band/live mode is not supported for VXLAN. 
- Second, terminated VXLAN IFA packets exported toward the collector do not contain terminator-node metadata. Consequently, the exported VXLAN telemetry represents the initiator and transit metadata, whereas L3 operation can represent all three roles.

## Design considerations before deployment

IFA inserts information into packets and, depending on the mode, creates additional traffic. Several design considerations therefore matter.

### Account for MTU

IFA metadata consumes packet space.

The initiator adds **40 bytes**, consisting of the IFA/base metadata structure, while an IFA transit hop adds **32 bytes** of additional metadata. Interfaces along the IFA path therefore need an MTU that accommodates the expected metadata growth. 

### Assign unique device IDs

Each participating hop should have a unique device ID. If automatic device-ID generation is used, the implementation uses the last 20 bits of the router ID.
 
### Choose the sampling rate carefully

More aggressive sampling produces more IFA copies in probe mode. That can increase load on egress and internal loopback resources used during the two-phase processing (EPRC: Egress Pipeline Recirculate). Sampling therefore needs to balance visibility against telemetry overhead. 

### Account for internal mirror resources

Configuring an IFA terminator creates an internal mirror session. This reduces the number of user-configurable mirror sessions from eight to seven.

## Scale and packet-processing considerations

The TH5 implementation can support a hop limit up to **250 hops**, including IFA and non-IFA devices between initiation and termination. However, metadata is appended only by IFA-enabled devices, so metadata-stack sizing represents the participating IFA hops rather than every physical hop along the path. 

There are also parsing constraints. The IFA base and metadata base headers need to fall within the first **190 bytes** for transit or termination processing; otherwise the packet can be treated as a non-IFA packet. 

## Interoperability

Below is the interoperability matrix of IFA 2.0 with QFX 524x.

Table: Interoperability matrix

| IFA 2.0 Initiator | IFA 2.0 Transit | IFA 2.0 Terminator |
|----------|----------|----------|
| QFX5240 (mode – live or probe)| QFX5120, QFX5130, QFX5230, QFX5240  | QFX5240 (mode – live or probe) |
| QFX5120 (only probe mode) | QFX5130, QFX5230, QFX 5240| QFX5240 (mode - probe) |
| QFX5240 (mode – probe)| QFX 5130, QFX5220, QFX 5230, QFX 5240 | QFX5120 (only probe mode) |

It is important to remember, interoperability should be validated against the intended role of each switch, not simply by checking whether a platform has IFA support.

## Know the current platform boundaries

IFA 2.0 on QFX524x has implementation-specific constraints that should be considered during design. Some of the important limitations are listed below: 
- no IFA 2.0 for L2 switched traffic;
- no metadata fragmentation;
- no PTP timestamping for the IFA implementation described;
- no payload/inner IFA processing for a VXLAN transit packet;
- IPv4-only IPFIX PSAMP export at the terminator;
- no IFA for BUM traffic;
- L3 and VXLAN IFA flow types cannot be configured simultaneously on the same device;
- VXLAN exports do not contain terminator metadata;
- only one active collector can be configured;
- For VxLAN flows, IFA terminated packets sent to collector will NOT have terminator node metadata.

## Lab observations

We validated using 3 switch QFX524x fabric with two leaves, a spine, Linux traffic endpoints, and collector functionality. Testing covered routed L3 and probe mode.
For our L3 probe-mode testing, the measured aggregate residence time across three reporting hops was approximately **2.005 us**, with individual hop measurements in approximately the **637 to 717 ns** range.

The block diagram below shows the topology: an Initiator (leaf), a Transit (spine), and a Terminator (leaf), with host1 and host2 communicating across them.

![lab setup](images/lab-setup-ef92d1.png)

**Initiator configuration:**

```plaintext
set services inband-flow-telemetry device-id 1
set services inband-flow-telemetry meta-data-stack-length 80
set services inband-flow-telemetry hop-limit 10
set services inband-flow-telemetry mode probe
set services inband-flow-telemetry flow-type l3
set services inband-flow-telemetry profile p1 sample-rate 1000
set interfaces et-0/0/31:1 unit 0 family ethernet-switching filter input IFA-INIT
set firewall family ethernet-switching filter IFA-INIT term t1 from ip-source-address 192.85.20.2/32
set firewall family ethernet-switching filter IFA-INIT term t1 from ip-destination-address 192.85.10.2/32
set firewall family ethernet-switching filter IFA-INIT term t1 then inband-flow-telemetry-init p1
set firewall family ethernet-switching filter IFA-INIT term default then accept
set firewall family ethernet-switching filter IFA-INIT term default then count IFA-Counter
```
Observations: 

Device-id, metadata stack length, hope limit, mode, flow-type and sample-rate are user defined. A sample rate of 1000 is configured. In an IFA setup, the Initiator switch needs to identify which specific flows should be tracked and have telemetry headers injected into them. A Layer 2 firewall filter named IFA-INIT is applied on ingress interface and source IP address to define match condition.

**Transit configuration:**
```plaintext
set services inband-flow-telemetry device-id 2
```
On transit, only defining the device-id is sufficient. Transit inserts the metadata whether the packet is in in-band or probe mode. 

**Terminator configuration:**

```plaintext
set services inband-flow-telemetry device-id 3
set services inband-flow-telemetry flow-type l3
set interfaces et-0/0/4 unit 0 family inet filter input IFA-TERM
set services inband-flow-telemetry profile p2 collector source-address 192.85.30.1
set services inband-flow-telemetry profile p2 collector destination-address 192.85.30.100
set services inband-flow-telemetry profile p2 collector destination-port 4739
set firewall family inet filter IFA-TERM term t1 then inband-flow-telemetry-terminate p2
set firewall family inet filter IFA-TERM term t2 then accept
set firewall family inet filter IFA-TERM term t1 then count IFA-Terminator
set firewall family inet filter IFA-TERM term other then accept
```
Observations:

Device-id, flow-type and filter are defined on the terminator. Also, collector information is defined on the Terminator. 1 IPFIX PSAMP packet will be sent to the collector for each IFA packet. Collector periodically syncs up to ToD within the wrap around time and use it along with 20-bit from metadata to derive Rx Timestamp seconds. 

Below is the decoder output when there is no congestion between the nodes. A decoder is used to analyze the collected flows at the collector. 

```plaintext
=========================================================================
[02:51:58] IFA Record | Seq:33489929 | Hops:3 | From:192.85.30.1
=========================================================================
  Switch                                      Latency (ns)   Latency (us)
  -----------------------------------------------------------------------
  Hop 1: IFA-Terminator (terminator)            637 ns       0.637 us
         Ingress:33  Egress:55  Speed:400Gbps  Queue:0  Congestion:False
         Egress queue TX: 264,454,022 bytes
         Current buffer occupancy: 508 bytes
         Peak buffer occupancy: N/A (peak buffer monitoring not enabled in CLI; 0xDEAD)
  Hop 2: IFA-Transit (transit/spine)            717 ns       0.717 us
         Ingress:11  Egress:33  Speed:800Gbps  Queue:0  Congestion:False
         Egress queue TX: 3,715,916,615 bytes
         Current buffer occupancy: 508 bytes
         Peak buffer occupancy: 11,097,260 bytes
  Hop 3: IFA-Initiator (initiator)              651 ns       0.651 us
         Ingress:86  Egress:81  Speed:100Gbps  Queue:0  Congestion:False
         Egress queue TX: 2,614,076,796 bytes
         Current buffer occupancy: 508 bytes
         Peak buffer occupancy: 11,097,260 bytes
  -----------------------------------------------------------------------
  Total end-to-end                            2,005 ns       2.005 us
```

Observations: 

A latency range between 637 ns to 717 ns is seen here with a total of 2005 ns across 3 nodes. Congestion status, total number of hops, device-id, Queue depth etc. are displayed. Ingress port and Egress port for each node is identified. This represents the hardware port and the following command displays the user identifiable port number. 

In the below output, we can identify Ingress port 33 and Egress port 55 of Terminator are channel-0/0/4:0 and channel-0/0/8:0 respectively.

```plaintext
Stream numbers corresponding to port numbers:
[vrf:none] root@IFA-Terminator:~# cli-pfe
root@IFA-Terminator:pfe> show picd channel summary 

channel_table :

 pfe     port    xcvr      rx     pfe             pfc
name               speed   chan_state    serdes_state   portE   bindE   rx        soak   inst   stream   status
----------------   -----   -----------   ------------   -----   -----   -------   ----   ----   ------   -------
channel-0/0/0:0    800G    Chan_Online   Init_Done      up      down    down      down      0       11   disable
channel-0/0/1:0    800G    Chan_Online   Unknown        up      down    unknown   down      0        9   disable
channel-0/0/2:0    800G    Chan_Online   Unknown        up      down    unknown   down      0        1   disable
channel-0/0/3:0    800G    Chan_Online   Unknown        up      down    unknown   down      0       19   disable
channel-0/0/4:0    800G    Chan_Online   Tune_Ok        up      up      up        up        0       33   disable
channel-0/0/5:0    800G    Chan_Online   Unknown        up      down    unknown   down      0       30   disable
channel-0/0/6:0    800G    Chan_Online   Init_Done      up      down    down      down      0       22   disable
channel-0/0/7:0    800G    Chan_Online   Unknown        up      down    unknown   down      0       41   disable
channel-0/0/8:0    400G    Chan_Online   Tune_Ok        up      up      up        up        0       55   disable
<<<<< truncated output >>>>>>
```

Now, congestion is introduced in the flow at the initiator . Below is the decoder output of the captured flow. 

```plaintext
=========================================================================
[03:30:24] IFA Record | Seq:44480917 | Hops:3 | From:192.85.30.1
=========================================================================
  Switch                                      Latency (ns)   Latency (us)
  -----------------------------------------------------------------------
  Hop 1: IFA-Terminator (terminator)            645 ns       0.645 us
         Ingress:33  Egress:55  Speed:400Gbps  Queue:0  Congestion:False
         Egress queue TX: 2,713,265,724 bytes
         Current buffer occupancy: 1,778 bytes
         Peak buffer occupancy: N/A (peak buffer monitoring not enabled in CLI; 0xDEAD)
  Hop 2: IFA-Transit (transit/spine)            716 ns       0.716 us
         Ingress:11  Egress:33  Speed:800Gbps  Queue:0  Congestion:False
         Egress queue TX: 2,815,033,987 bytes
         Current buffer occupancy: 1,778 bytes
         Peak buffer occupancy: 11,097,260 bytes
  Hop 3: IFA-Initiator (initiator)       10,320,930 ns   10320.930 us
         Ingress:86  Egress:81  Speed:100Gbps  Queue:0  Congestion:False
         Egress queue TX: 2,756,970,746 bytes
         Current buffer occupancy: 15,287,498 bytes
         Peak buffer occupancy: 11,097,260 bytes
  -----------------------------------------------------------------------
  Total end-to-end                       10,322,291 ns    10322.291 us
```

In the above output, at the initiator the latency increased to 10,320,930 ns which contributed to the total increase in latency across all nodes. 

***Note:** These values should be treated as observations from this particular validation environment rather than universal QFX forwarding-latency specifications.*

The more important result is the granularity of the information: IFA allowed latency to be isolated on a per-hop basis and correlated with packet and queue metadata.

## Conclusion

As modern QFX fabrics support increasingly demanding AI/ML, HPC, storage, and distributed applications, observability needs to evolve from simply collecting counters toward understanding the experience of traffic as it moves through the network.

IFA 2.0 provides that additional dimension.

By accumulating telemetry across the forwarding path, it can expose **per-hop residence time, ingress and egress ports, queue information, timestamps, buffer occupancy, and congestion state,** allowing an operator to move from an end-to-end symptom toward a specific point in the fabric. 

The QFX524x implementation is particularly interesting because Tomahawk 5 performs the IFA telemetry processing in hardware, while the terminator exports the telemetry-bearing packet through IPFIX PSAMP. That architecture delivers data-plane telemetry without placing the measurement operation on the host CPU, but it also introduces practical considerations such as PSAMP decoding, sampling design, MTU sizing, and collector reachability. 

## Acknowledgements

I would like to sincerely thank my colleagues from the DCN PLM and TME teams for their collaboration, valuable feedback, and support throughout this work. 

Special thanks to **Ridha Hamidi** for his guidance and contribution in building the demo and for sharing his technical expertise and insights throughout the process. Also, thanks to **Riti Sharma** in her support for the lab. 

