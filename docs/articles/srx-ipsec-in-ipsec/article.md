# SRX IPsec-in-IPsec

**Karel Hendrych, Mark Barrett - 2026-12-18**

![SRX4700 - Double IPsec](./images/figure1.png)

## Abstract

This article describes advancements to the HPE Juniper SRX firewall in high-speed encryption for scenarios involving nested encrypted tunnels. The characteristics of inner flows create challenges for equipment processing the outer encryption.

## Introduction

In our previous TechPost article we discussed the new inline IPsec feature that came in Junos 25.2 for the SRX4700. This was published here [SRX4700 100Gbps Full Duplex IPsec tunnel](https://techpost.hpe.com/articles/srx4700-100gbps-full-duplex-ipsec-tunnel/article/). For straightforward IPsec use cases this demonstrated the game-changing power of HPE Juniper TRIO silicon to create an order of magnitude performance improvement over previous IPsec solutions.

With the addition of features in Junos 25.2 through 26.2, service chaining this capability with other SRX features creates unique solutions in the marketplace and solves what have previously been hard problems where there are elephant flows within a single IPsec tunnel. These solutions included in this article and lab cover:

- Carriage of already encrypted traffic over ESP transports to be encrypted by the SRX4700.
- Double encryption of traffic using both IPsec and MACsec on the SRX4700.

What has been added is the ability of ESP (IP protocol 50) traffic to be service offloaded to TRIO hardware - this is in addition to TCP and UDP flows that have existed for more than a decade on TRIO-based SRX. This feature was introduced in 25.2R2, 25.4R1. In Junos 26.2 MACsec enhancements to encrypt at the IFL level and configurable MKA advertisement addresses (WAN MACsec) were added for a comprehensive showcase of SRX4700 capabilities.

## Design Principles and Discussion

### Double Encryption

In sensitive environments the requirement to carry already encrypted traffic is well entrenched due to classification rules. Programs in the USA such as Commercial Solutions for Classified Networks (CSfC) already cater for this style of architecture explicitly. In the past, these solutions were hampered by the total throughput achievable, as already encrypted networks have elephant flow characteristics that previously were only reasonably treatable with L2 MACsec solutions. With TRIO hardware acceleration of both ESP traffic and SRX4700 inline IPsec traffic, using IPsec as the outside encapsulation is no longer a limitation.

For those not familiar with this government use case, this approach is useful where VLAN separation is deemed not sufficient from a security point of view. An IPsec tunnel construct effectively hides the flows of traffic so administrators in the general or transport network have no view of the flows. Some examples could include: fraud/investigation sections of financial service organizations where the fraud may be both inside and outside the organization; research and engineering where segmented networks should be instantiated to protect intellectual property; or transporting dangerous attack traffic within a security research firm.

This is shown below. The enclave network sees the SRXs at the top of the picture as a transport network. What leaves the enclave network is ESP traffic, with a security association from the enclave network router (in this picture it's an MX301, but in the lab we'll use a virtual router instance on the SRX4700) - this traffic is not particularly inspectable as it is wrapped in an IPsec tunnel so the nature of the transactions in the enclave network remains hidden from the base or transport network. On the link between each of the SRXs the enclave network traffic appears as IPsec in IPsec.

![IPsec in IPsec concept](./images/figure2.png)

The nature of IPsec encapsulation using tunnel mode puts all traffic sitting behind the encrypting tunnel point in effect creating a single elephant flow to the transport layer for that tunnel. This is shown below.

![Detail of ESP in ESP headers relating to the IPsec in IPsec concept](./images/figure3.png)

For flow-based devices, single elephant flows in the past have been problematic, as forwarding them at multi-Mpps-based rates has not been possible. This has completely changed with TRIO ESP acceleration in conjunction with inline-IPsec.

### Double Encrypted Traffic - IPsec and MACsec

For those who have Layer 2 transports in the WAN, the SRX4700 can facilitate a double encryption of traffic within the device where the IPsec tunnel is routed over a L2 transport that is protected by MACsec. MACsec encryption is completely handed off to hardware on the SRX4700 once a security association is created. This in essence comes for "free" other than some very minor configuration and of course the MACsec packet overhead. From Junos 26.2, the MACsec feature support is enhanced to attach MACsec to an IFL rather than the IFD on the SRX4700.

In addition, MKA advertisements can be tailored to use different MAC addresses to traverse across L2 transports that may have devices from the service provider's infrastructure that understand MACsec and consume MKA advertisements. This stops MACsec MKA negotiations with the intended peer device and by changing the MAC address they reach the peer device.

Customers who have this WAN transport use case may choose to implement MACsec to protect the asymmetric IKE negotiation even with [RFC 8784 key mixing](https://networkingdocs.hpe.com/documentation/us/en/software/junos/vpn-ipsec/topics/topic-map/quantum-safe-ipsec-vpn.html) until PQC algorithms start arriving in Junos.

### Inline IPsec Licensing

Inline IPsec on the SRX (and MX, which is out of scope here) is subject to strictly enforced licensing. An Inline IPsec license can activate one of two tiers: up to 250 Gbps or up to 500 Gbps. These tiers enable one or two TRIO chipset encryption engines, respectively. They are based on clear-text SOF throughput capacity: 700 Gbps maps to 250 Gbps of Inline IPsec capacity, while 1,400 Gbps maps to 500 Gbps. Here's an example of an SRX4700-1400 licensed for 500 Gbps of Inline IPsec capacity:

```plaintext
show system license
                               Licensed     Licensed    Licensed
                                Feature      Feature     Feature
Feature name                       used    installed      needed
Inline IPsec                          1            1           0
SOF Throughput Capacity            1400         1400           0
```

## Demo Topology

The demo topology consolidates four devices or, more typically, four pairs in a production deployment into a pair of SRX4700s. This saves on high-end equipment needed for the lab and demonstrates Junos's ability to create virtual routers. As a side effect, this design demonstrates TRIO offloading performance by applying twice the load typically seen in the real world (double encrypting with IPsec in the same device).

On the left, traffic traverses the inner zones and undergoes the first IPsec pass, generating inner ESP traffic (a tunnel between the *inner-untrust* zones). An external device - HPE PTX - transports this traffic between the *inner-untrust* and *outer-trust* zones. The *outer-trust* zone then serves as the entry point for a second layer of IPsec encryption, with the resulting traffic transported between the *outer-untrust* zones.

MACsec is enabled on the SRX4700's *inner-untrust* and *outer-trust* bound logical interfaces, as well as between the SRX4700 *outer-untrust* zones. The former MACsec layer is included purely to showcase the SRX4700's capabilities, as internal traffic would also be MACsec-encrypted in this design. Consequently, traffic between the devices is protected by three layers of encryption on the outer-untrust side.

![Demo topology](./images/figure4.png)

The Junos software release tested was 26.2R1-S2.3.

## Configuration Breakdown

This chapter walks through the configuration of SRX4700-201 and its final section covers the differences between SRX4700-206 and SRX4700-201. The complete configuration files are in [Appendix 1](https://techpost.hpe.com/articles/srx-ipsec-in-ipsec/article/#appendix-1-complete-srx-configuration).

A previous article on [SRX4700 100Gbps tunnels](https://techpost.hpe.com/articles/srx4700-100gbps-full-duplex-ipsec-tunnel/article/) explains some items in greater detail and will be referenced throughout this walkthrough. The main differences are the two IPsec passes on the same device and the MACsec configuration.

> Sidenote - although this article uses Pre-Shared Keys for IPsec, the SRX supports RSA-4096 and ECDSA-384/521 certificates, as well as DH groups 20 and 21 (384-bit and 521-bit ECP) for more modern IKE negotiation.

### SRX4700-201

Both PICs are configured in a mode with 1x400GE, 2x100GE, and 2x50GE (with 25GE, 10GE, 1GE capability), where the 400GE interfaces *et-1/0/0* and *et-1/1/0* are used to carry the 100 Gbps of traffic, including encapsulation overhead:

```plaintext
set chassis fpc 1 pic 0 port-profile B-1X400G-2X100G-2X50G
set chassis fpc 1 pic 1 port-profile B-1X400G-2X100G-2X50G
```

The interfaces are connected to an HPE PTX to simulate the WAN between the SRX4700s using VLANs to steer the traffic as needed. Likewise, the routing instances on each SRX4700 are similarly connected.

Interface addressing reflects the topology and includes tunnel-interface addresses for troubleshooting:

```plaintext
edit interfaces

set et-1/0/0 vlan-tagging
set et-1/0/0 mtu 9000
set et-1/0/0 unit 1060 description inner-trust
set et-1/0/0 unit 1060 vlan-id 1060
set et-1/0/0 unit 1060 family inet address 192.168.0.1/24
set et-1/0/0 unit 1061 description inner-untrust
set et-1/0/0 unit 1061 vlan-id 1061
set et-1/0/0 unit 1061 family inet address 192.168.1.10/24

set et-1/1/0 vlan-tagging
set et-1/1/0 mtu 9000
set et-1/1/0 unit 1061 description outer-trust
set et-1/1/0 unit 1061 vlan-id 1061
set et-1/1/0 unit 1061 family inet address 192.168.1.1/24
set et-1/1/0 unit 1062 description outer-untrust
set et-1/1/0 unit 1062 vlan-id 1062
set et-1/1/0 unit 1062 family inet address 192.168.2.1/24

set st0 unit 0 description outer-vpn
set st0 unit 0 family inet address 192.168.10.0/31
set st0 unit 1 description inner-vpn
set st0 unit 1 family inet address 192.168.10.2/31

top
```

Interface bindings and static routes in the *vr-inner* and *vr-outer* routing instances for the two IPsec engine passes and the MACsec technology demonstration described later:

```plaintext
edit routing-instances

set vr-inner instance-type virtual-router
set vr-inner routing-options static route 192.168.3.0/24 next-hop 192.168.1.1
set vr-inner routing-options static route 192.168.4.0/24 next-hop st0.1
set vr-inner interface et-1/0/0.1060
set vr-inner interface et-1/0/0.1061
set vr-inner interface st0.1

set vr-outer instance-type virtual-router
set vr-outer routing-options static route 192.168.3.0/24 next-hop st0.0
set vr-outer interface et-1/1/0.1061
set vr-outer interface et-1/1/0.1062
set vr-outer interface st0.0

top
```

Interface-to-zone assignments reflect the topology:

```plaintext
edit security zones

set security-zone outer-untrust interfaces et-1/1/0.1062 host-inbound-traffic system-services ping
set security-zone outer-untrust interfaces et-1/1/0.1062 host-inbound-traffic system-services ike
set security-zone outer-trust interfaces et-1/1/0.1061 host-inbound-traffic system-services ping
set security-zone inner-trust interfaces et-1/0/0.1060 host-inbound-traffic system-services ping
set security-zone inner-untrust interfaces et-1/0/0.1061 host-inbound-traffic system-services ping
set security-zone inner-untrust interfaces et-1/0/0.1061 host-inbound-traffic system-services ike
set security-zone outer-vpn interfaces st0.0 host-inbound-traffic system-services ping
set security-zone inner-vpn interfaces st0.1 host-inbound-traffic system-services ping

top
```

The post-quantum security add-on and IKE settings are covered in the previous article. The difference here is the additional IKE gateway:

```plaintext
edit security key-manager

set profiles ppk-profile-1 static key-id ascii-text "<SNIP>"
set profiles ppk-profile-1 static key ascii-text "<SNIP>"

top

edit security ike

set proposal ike-proposal-1 authentication-method pre-shared-keys
set proposal ike-proposal-1 dh-group group20
set proposal ike-proposal-1 encryption-algorithm aes-256-gcm
set proposal ike-proposal-1 lifetime-seconds 28800

set policy ike-policy-1 proposals ike-proposal-1
set policy ike-policy-1 pre-shared-key ascii-text "<SNIP>"

set gateway SRX4700-206-outer ike-policy ike-policy-1
set gateway SRX4700-206-outer address 192.168.2.2
set gateway SRX4700-206-outer dead-peer-detection
set gateway SRX4700-206-outer external-interface et-1/1/0.1062
set gateway SRX4700-206-outer local-address 192.168.2.1
set gateway SRX4700-206-outer version v2-only
set gateway SRX4700-206-outer ppk-profile ppk-profile-1

set gateway SRX4700-206-inner ike-policy ike-policy-1
set gateway SRX4700-206-inner address 192.168.3.10
set gateway SRX4700-206-inner dead-peer-detection
set gateway SRX4700-206-inner external-interface et-1/0/0.1061
set gateway SRX4700-206-inner local-address 192.168.1.10
set gateway SRX4700-206-inner version v2-only
set gateway SRX4700-206-inner ppk-profile ppk-profile-1

top
```

The IPsec configuration is straightforward; the difference is that it includes two VPN tunnels, one for inner IPsec and one for outer IPsec:

```plaintext
edit security ipsec

set proposal ipsec-proposal-1 extended-sequence-number
set proposal ipsec-proposal-1 encryption-algorithm aes-256-gcm
set proposal ipsec-proposal-1 lifetime-seconds 3600

set policy ipsec-policy-1 perfect-forward-secrecy keys group20
set policy ipsec-policy-1 proposals ipsec-proposal-1

set vpn SRX4700-206-outer bind-interface st0.0
set vpn SRX4700-206-outer ike gateway SRX4700-206-outer
set vpn SRX4700-206-outer ike anti-replay-window-size 4096
set vpn SRX4700-206-outer ike ipsec-policy ipsec-policy-1
set vpn SRX4700-206-outer establish-tunnels immediately

set vpn SRX4700-206-inner bind-interface st0.1
set vpn SRX4700-206-inner ike gateway SRX4700-206-inner
set vpn SRX4700-206-inner ike anti-replay-window-size 4096
set vpn SRX4700-206-inner ike ipsec-policy ipsec-policy-1
set vpn SRX4700-206-inner establish-tunnels immediately

top
```

The security policies are simple: on the inner side, they allow all traffic to and from the VPN. On the outer side, they allow only VPN traffic and ICMP echo requests in both directions between the inner peers.

```plaintext
set applications application ESP protocol 50

edit security address-book global

set address SRX4700-201-inner-untrust 192.168.1.10/32
set address SRX4700-206-inner-untrust 192.168.3.10/32

top

edit security policies

set from-zone inner-trust to-zone inner-vpn policy inner-allow-out match source-address any
set from-zone inner-trust to-zone inner-vpn policy inner-allow-out match destination-address any
set from-zone inner-trust to-zone inner-vpn policy inner-allow-out match application any
set from-zone inner-trust to-zone inner-vpn policy inner-allow-out then permit

set from-zone inner-vpn to-zone inner-trust policy inner-allow-in match source-address any
set from-zone inner-vpn to-zone inner-trust policy inner-allow-in match destination-address any
set from-zone inner-vpn to-zone inner-trust policy inner-allow-in match application any
set from-zone inner-vpn to-zone inner-trust policy inner-allow-in then permit

set from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match source-address SRX4700-201-inner-untrust
set from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match destination-address SRX4700-206-inner-untrust
set from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match application junos-ike
set from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match application junos-icmp-ping
set from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match application ESP
set from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out then permit

set from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match source-address SRX4700-206-inner-untrust
set from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match destination-address SRX4700-201-inner-untrust
set from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match application junos-ike
set from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match application junos-icmp-ping
set from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match application ESP
set from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in then permit

set global policy final-deny match source-address any
set global policy final-deny match destination-address any
set global policy final-deny match application any
set global policy final-deny then deny

top
```

Base MACsec settings where the MACsec association between inner and outer instance within the same device is a technology demonstrator; in production there would only be MACsec associations to next hop devices.

There are three important things to consider with this lab. First is using extended packet numbering (XPN) for the MACsec associations. On high-speed interfaces default packet numbering for MACsec associations can loop quickly meaning your session will be changing keys more often than desired. But conversely with XPN, you should put in a fail-safe timer to rekey the session by a maximum time interval. Depending on how busy the high-speed link is from a PPS perspective, the SAK rekey can be over a very extended time when using XPN meaning the actual data encrypting key is used for an extended time that again is not desired. The time of 3600s was chosen because that is the default timer that is used for IPsec key timeouts.

The second configuration tip is using EAPoL advertisement address override. The lab setup uses an HPE PTX device as transport between the elements in the lab. The PTX is a MACsec capable device. When the PTX sees default EAPoL advertisements the PTX tries to process them and stops end to end negotiation. To work around this issue, EAPoL advertisements are moved to the LLDP-multicast address.

The third and final configuration tip is deploying MACsec on an IFL basis rather than an IFD basis. This is instantiated when binding the interface to the connectivity association. Prior to Junos 26.2 for the SRX4700s this was only allowed on the whole of interface (IFD) basis. From Junos 26.2 this can be applied on an IFL basis by using the *unit* keyword and effectively encrypts on a VLAN basis.

```plaintext
edit security macsec

set connectivity-association ca-outer-untrust-outer-untrust cipher-suite gcm-aes-xpn-256
set connectivity-association ca-outer-untrust-outer-untrust security-mode static-cak
set connectivity-association ca-outer-untrust-outer-untrust mka sak-rekey-interval 3600
set connectivity-association ca-outer-untrust-outer-untrust mka key-server-priority 255
set connectivity-association ca-outer-untrust-outer-untrust mka eapol-address lldp-multicast
set connectivity-association ca-outer-untrust-outer-untrust pre-shared-key ckn <SNIP>
set connectivity-association ca-outer-untrust-outer-untrust pre-shared-key cak "<SNIP>"

set connectivity-association ca-outer-trust-inner-untrust cipher-suite gcm-aes-xpn-256
set connectivity-association ca-outer-trust-inner-untrust security-mode static-cak
set connectivity-association ca-outer-trust-inner-untrust mka sak-rekey-interval 3600
set connectivity-association ca-outer-trust-inner-untrust mka key-server-priority 255
set connectivity-association ca-outer-trust-inner-untrust mka eapol-address lldp-multicast
set connectivity-association ca-outer-trust-inner-untrust pre-shared-key ckn <SNIP>
set connectivity-association ca-outer-trust-inner-untrust pre-shared-key cak "<SNIP>"

set connectivity-association ca-inner-untrust-outer-trust cipher-suite gcm-aes-xpn-256
set connectivity-association ca-inner-untrust-outer-trust security-mode static-cak
set connectivity-association ca-inner-untrust-outer-trust mka sak-rekey-interval 3600
set connectivity-association ca-inner-untrust-outer-trust mka key-server-priority 1
set connectivity-association ca-inner-untrust-outer-trust mka eapol-address lldp-multicast
set connectivity-association ca-inner-untrust-outer-trust pre-shared-key ckn <SNIP>
set connectivity-association ca-inner-untrust-outer-trust pre-shared-key cak "<SNIP>"

set interfaces et-1/0/0 unit 1061 connectivity-association ca-inner-untrust-outer-trust
set interfaces et-1/1/0 unit 1061 connectivity-association ca-outer-trust-inner-untrust
set interfaces et-1/1/0 unit 1062 connectivity-association ca-outer-untrust-outer-untrust

top
```

Finally, disabling all ALGs, disabling accelerated first-packet drops, and enabling strict SYN checking:

```plaintext
set security alg dns disable
set security alg ftp disable
set security alg msrpc disable
set security alg sunrpc disable
set security alg talk disable
set security alg tftp disable
set security alg pptp disable

set security flow drop-flow max-sessions 0
set security flow tcp-session strict-syn-check
```

### SRX4700-206

The following block lists the differences for SRX4700-206 relative to SRX4700-201; Appendix 1 contains the complete configuration. The differences are the IKE gateway and VPN names; the mirrored local and remote addresses; the IKE gateway referenced by each VPN; interface units that match the VLAN numbering scheme; and the reversed MACsec key-server priority on the outer side. In addition, SRX4700-206 does not have the *establish-tunnels immediately* setting, which is typically configured on only one side of an IPsec tunnel:

```plaintext
set interfaces et-1/0/0 unit 1063 description inner-untrust
set interfaces et-1/0/0 unit 1063 vlan-id 1063
set interfaces et-1/0/0 unit 1063 family inet address 192.168.3.10/24
set interfaces et-1/0/0 unit 1064 description inner-trust
set interfaces et-1/0/0 unit 1064 vlan-id 1064
set interfaces et-1/0/0 unit 1064 family inet address 192.168.4.1/24

set interfaces et-1/1/0 unit 1062 description outer-untrust
set interfaces et-1/1/0 unit 1062 vlan-id 1062
set interfaces et-1/1/0 unit 1062 family inet address 192.168.2.2/24
set interfaces et-1/1/0 unit 1063 description outer-trust
set interfaces et-1/1/0 unit 1063 vlan-id 1063
set interfaces et-1/1/0 unit 1063 family inet address 192.168.3.1/24

set interfaces st0 unit 0 description outer-vpn
set interfaces st0 unit 0 family inet address 192.168.10.1/31
set interfaces st0 unit 1 description inner-vpn
set interfaces st0 unit 1 family inet address 192.168.10.3/31

set routing-instances vr-inner routing-options static route 192.168.0.0/24 next-hop st0.1
set routing-instances vr-inner routing-options static route 192.168.1.0/24 next-hop 192.168.3.1
set routing-instances vr-inner interface et-1/0/0.1063
set routing-instances vr-inner interface et-1/0/0.1064

set routing-instances vr-outer routing-options static route 192.168.1.0/24 next-hop st0.0
set routing-instances vr-outer interface et-1/1/0.1062
set routing-instances vr-outer interface et-1/1/0.1063

set security zones security-zone outer-untrust interfaces et-1/1/0.1062 host-inbound-traffic system-services ping
set security zones security-zone outer-untrust interfaces et-1/1/0.1062 host-inbound-traffic system-services ike
set security zones security-zone outer-trust interfaces et-1/1/0.1063 host-inbound-traffic system-services ping
set security zones security-zone inner-trust interfaces et-1/0/0.1064 host-inbound-traffic system-services ping
set security zones security-zone inner-untrust interfaces et-1/0/0.1063 host-inbound-traffic system-services ping
set security zones security-zone inner-untrust interfaces et-1/0/0.1063 host-inbound-traffic system-services ike

set security ike gateway SRX4700-201-outer address 192.168.2.1
set security ike gateway SRX4700-201-outer local-address 192.168.2.2
set security ike gateway SRX4700-201-inner address 192.168.1.10
set security ike gateway SRX4700-201-inner external-interface et-1/0/0.1063
set security ike gateway SRX4700-201-inner local-address 192.168.3.10

set security ipsec vpn SRX4700-201-outer ike gateway SRX4700-201-outer
set security ipsec vpn SRX4700-201-inner ike gateway SRX4700-201-inner

set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match source-address SRX4700-206-inner-untrust
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match destination-address SRX4700-201-inner-untrust
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match source-address SRX4700-201-inner-untrust
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match destination-address SRX4700-206-inner-untrust

set security macsec connectivity-association ca-outer-untrust-outer-untrust mka key-server-priority 1
set security macsec interfaces et-1/0/0 unit 1063 connectivity-association ca-inner-untrust-outer-trust
set security macsec interfaces et-1/1/0 unit 1063 connectivity-association ca-outer-trust-inner-untrust
```

## Validation

The validation section evaluates the chained devices' capabilities by running a single bidirectional UDP elephant flow between endpoints *192.168.0.10* and *192.168.4.10* as close as possible to 100 Gbps line rate. The traffic uses an IMIX-like mix, with a 7:4:1 ratio of 78-, 570-, and 1,400-byte frames. This test case is intentionally arbitrary: its purpose is to pass real-life ESP traffic through the outer IPsec encryption layer, although most use cases would require only one pass in one device. Each packet from the tester is subject to five rounds of encryption/decryption (inner IPsec, twice inner MACsec, outer IPsec, outer MACsec), with a peak of three encapsulations between the two SRX4700s.

### IPsec and MACsec Associations

Two IPsec CHILD SAs must be present: one for inner encryption and one for outer encryption, from the perspective of SRX4700-201:

```plaintext
  show security ipsec security-associations

  Total active tunnels: 2     Total IPsec sas: 2
  ID      Algorithm       SPI      Life:sec/kb  Mon lsys Port  Gateway
  <500002 ESP:aes-gcm-256/aes256-gcm 0xb12015cc 2681/ unlim - root 500 192.168.2.2
  >500002 ESP:aes-gcm-256/aes256-gcm 0xfb68403a 2681/ unlim - root 500 192.168.2.2
  <500004 ESP:aes-gcm-256/aes256-gcm 0xbdb7ee79 2694/ unlim - root 500 192.168.3.10
  >500004 ESP:aes-gcm-256/aes256-gcm 0xfca62a2d 2694/ unlim - root 500 192.168.3.10
```

Both IPsec CHILD SAs must have the hardware-offload flag set:

```plaintext
  show security ipsec security-associations extensive | match offload

  Hardware Offloaded: Yes
  Hardware Offloaded: Yes
```

The hardware-offload flag is also shown in the tunnel-up log:

```plaintext
IKE_VPN_UP_ALARM_USER: VPN SRX4700-206-inner from 192.168.3.10 is up. Local-ip: 192.168.1.10, gateway name: SRX4700-206-inner, vpn name: SRX4700-206-inner, tunnel-id: 500004, 
tunnel type: regular-tunnel, local tunnel-if: st0.1, remote tunnel-ip: 192.168.3.10, Local IKE-ID: 192.168.1.10, Remote IKE-ID: 192.168.3.10, AAA username: Not-applicable, VR 
id: root, Traffic-selector: default_any_any_v4, Traffic-selector local ID: ipv4(0,0-65535,0.0.0.0-255.255.255.255) , Traffic-selector remote ID: ipv4(0,0-65535,0.0.0.0-
255.255.255.255) , SA Type: dynamic, Service Offload: Yes
```

MACsec connections: between the *inner-untrust* and *outer-trust* zones within SRX4700-201, and between the SRX4700s on the *outer-untrust* side:

```plaintext
show security macsec connections

    Interface name: et-1/0/0.1061
        CA name: ca-inner-untrust-outer-trust
        Cipher suite: GCM-AES-XPN-256 Encryption: on
        Key server offset: 0        Include SCI: no
        Replay protect: off         Replay window: 0
          Outbound secure channels
            SC Id: E4:5E:CC:BC:86:29/5
            Outgoing packet number: 2
            Secure associations
            AN: 2 Status: inuse Create time: 00:07:35
          Inbound secure channels
            SC Id: E4:5E:CC:BC:87:19/6
            Secure associations
            AN: 2 Status: inuse Create time: 00:07:35

    Interface name: et-1/1/0.1061
        CA name: ca-outer-trust-inner-untrust
        Cipher suite: GCM-AES-XPN-256 Encryption: on
        Key server offset: 0        Include SCI: no
        Replay protect: off         Replay window: 0
          Outbound secure channels
            SC Id: E4:5E:CC:BC:87:19/6
            Outgoing packet number: 2
            Secure associations
            AN: 2 Status: inuse Create time: 00:07:34
          Inbound secure channels
            SC Id: E4:5E:CC:BC:86:29/5
            Secure associations
            AN: 2 Status: inuse Create time: 00:07:34

    Interface name: et-1/1/0.1062
        CA name: ca-outer-untrust-outer-untrust
        Cipher suite: GCM-AES-XPN-256 Encryption: on
        Key server offset: 0        Include SCI: no
        Replay protect: off         Replay window: 0
          Outbound secure channels
            SC Id: E4:5E:CC:BC:87:19/7
            Outgoing packet number: 1
            Secure associations
            AN: 3 Status: inuse Create time: 00:02:04
          Inbound secure channels
            SC Id: E8:A5:5A:62:36:B1/6
            Secure associations
            AN: 3 Status: inuse Create time: 00:02:04
```

### Tunnel distribution in PFE

An important performance consideration is how IPsec CHILD SAs are distributed between the two YT TRIO silicon crypto engines, each mapped to a YT slice. The distribution is round-robin. If only one slice is processing crypto operations, a possible cause is license eligibility: an Inline IPsec license may be present, but without the 1,400 Gbps offload capacity. The following output shows the two SA pairs distributed between slices 0 and 1:

```plaintext
request pfe execute target fpc1 command "show jnh security ipsec sadb table"

   Rec#   Crypto-id   Slice-number  Is-encrypt   Tunnel-id   Session-token   Cmd   Tunnel    Good-pkts  Fail-pkts
=================================================================================================================
 0x1634          3            0      encrypt       500002        24587       2     IPv4     63530733            0
 0x22f3          3            1      encrypt       500004        20492       2     IPv4     63532419            0
 0x2a16          3            1      decrypt       500004        20492       2     IPv4     63533536            0
 0x47cd          3            0      decrypt       500002        24587       2     IPv4     63536452            0

 Slice0 SA Count:         2
 Slice1 SA Count:         2
   IPv4 SA Count:         4
   IPv6 SA Count:         0
 DecryptSA Count:         2
 EncryptSA Count:         2
```

> Note: the request pfe execute is a hidden command.

### SRX Session View

Two sessions traverse the SRX: UDP sessions between the endpoints and ESP traffic between the inner-untrust zones:

```plaintext
show security flow session

<SNIP>
Session ID: 30068264221, Policy name: inner-allow-out/4, Timeout: 57, Session State: Valid
  In: 192.168.0.10/1024 --> 192.168.4.10/1024;udp, Conn Tag: 0x0, If: et-1/0/0.1060, Pkts: 946295796, Bytes: 312459176202,
  Out: 192.168.4.10/1024 --> 192.168.0.10/1024;udp, Conn Tag: 0x0, If: st0.1, Pkts: 946298333, Bytes: 312431953068,


Session ID: 30086791169, Policy name: inner-peer-allow-out/6, Timeout: 1797, Session State: Valid
  In: 192.168.1.10/0 --> 192.168.3.10/0;esp, Conn Tag: 0x0, If: et-1/1/0.1061, Pkts: 946270027, Bytes: 365284106416,
  Out: 192.168.3.10/0 --> 192.168.1.10/0;esp, Conn Tag: 0x0, If: st0.0, Pkts: 946276240, Bytes: 365258384596,
<SNIP>
```

### 100 Gbps Full-Duplex Captures

The first thing to observe on the SRX is that the packet rates are twice those seen by the tester below: every physical and tunnel interface sees ingress traffic in both directions, at a combined rate of approximately 67 Mpps. Outputs from the *monitor interface traffic* command, packet and bit rates:

```plaintext
srx4700-201                       Seconds: 3                   Time: 17:55:22

Interface    Link  Input packets        (pps)     Output packets        (pps)
<SNIP>
 et-1/0/0      Up   172808768990   (67,121,571)     172785489743   (67,121,597)
 et-1/1/0      Up   172786703162   (67,121,127)     172786261635   (67,121,650)
 st0           Up   172212881592   (67,125,018)     173342598242   (67,120,291)
<SNIP>
```

Corresponding bit rates (L3), including IPsec overhead (captured on *et-1/1/0*):

```plaintext
srx4700-201                       Seconds: 64                  Time: 17:56:23

Interface    Link     Input bytes        (bps)      Output bytes        (bps)
<SNIP>
 et-1/0/0      Up  63325348884246(192,274,767,560)    63349173232767(192,272,050,992)
 et-1/1/0      Up  73207996241548(222,298,765,944)    73239399743313(222,299,008,832)
 st0           Up  63128385629101(192,271,493,744)    73453907346040(222,294,437,104)
<SNIP>
```

Screenshots from the Keysight IxNetwork tester showing Tx and Rx frame and bit rates at 100GE port close to 100% rate, with the specified packet mix in both directions and 0.000% packet loss:

![IXIA Results](./images/figure5.png)

And the tester's human-readable Tx/Rx gauges:

![IXIA Gauges](./images/figure6.png)

## Appendix 1 - Complete SRX Configuration

### SRX4700-201

```plaintext
set chassis fpc 1 pic 0 port-profile B-1X400G-2X100G-2X50G
set chassis fpc 1 pic 1 port-profile B-1X400G-2X100G-2X50G
set security ike proposal ike-proposal-1 authentication-method pre-shared-keys
set security ike proposal ike-proposal-1 dh-group group20
set security ike proposal ike-proposal-1 encryption-algorithm aes-256-gcm
set security ike proposal ike-proposal-1 lifetime-seconds 28800
set security ike policy ike-policy-1 proposals ike-proposal-1
set security ike policy ike-policy-1 pre-shared-key ascii-text "<SNIP>"
set security ike gateway SRX4700-206-outer ike-policy ike-policy-1
set security ike gateway SRX4700-206-outer address 192.168.2.2
set security ike gateway SRX4700-206-outer dead-peer-detection
set security ike gateway SRX4700-206-outer external-interface et-1/1/0.1062
set security ike gateway SRX4700-206-outer local-address 192.168.2.1
set security ike gateway SRX4700-206-outer version v2-only
set security ike gateway SRX4700-206-outer ppk-profile ppk-profile-1
set security ike gateway SRX4700-206-inner ike-policy ike-policy-1
set security ike gateway SRX4700-206-inner address 192.168.3.10
set security ike gateway SRX4700-206-inner dead-peer-detection
set security ike gateway SRX4700-206-inner external-interface et-1/0/0.1061
set security ike gateway SRX4700-206-inner local-address 192.168.1.10
set security ike gateway SRX4700-206-inner version v2-only
set security ike gateway SRX4700-206-inner ppk-profile ppk-profile-1
set security ipsec proposal ipsec-proposal-1 extended-sequence-number
set security ipsec proposal ipsec-proposal-1 encryption-algorithm aes-256-gcm
set security ipsec proposal ipsec-proposal-1 lifetime-seconds 3600
set security ipsec policy ipsec-policy-1 perfect-forward-secrecy keys group20
set security ipsec policy ipsec-policy-1 proposals ipsec-proposal-1
set security ipsec vpn SRX4700-206-outer bind-interface st0.0
set security ipsec vpn SRX4700-206-outer ike gateway SRX4700-206-outer
set security ipsec vpn SRX4700-206-outer ike anti-replay-window-size 4096
set security ipsec vpn SRX4700-206-outer ike ipsec-policy ipsec-policy-1
set security ipsec vpn SRX4700-206-outer establish-tunnels immediately
set security ipsec vpn SRX4700-206-inner bind-interface st0.1
set security ipsec vpn SRX4700-206-inner ike gateway SRX4700-206-inner
set security ipsec vpn SRX4700-206-inner ike anti-replay-window-size 4096
set security ipsec vpn SRX4700-206-inner ike ipsec-policy ipsec-policy-1
set security ipsec vpn SRX4700-206-inner establish-tunnels immediately
set security zones security-zone outer-untrust interfaces et-1/1/0.1062 host-inbound-traffic system-services ping
set security zones security-zone outer-untrust interfaces et-1/1/0.1062 host-inbound-traffic system-services ike
set security zones security-zone outer-trust interfaces et-1/1/0.1061 host-inbound-traffic system-services ping
set security zones security-zone inner-trust interfaces et-1/0/0.1060 host-inbound-traffic system-services ping
set security zones security-zone inner-untrust interfaces et-1/0/0.1061 host-inbound-traffic system-services ping
set security zones security-zone inner-untrust interfaces et-1/0/0.1061 host-inbound-traffic system-services ike
set security zones security-zone outer-vpn interfaces st0.0 host-inbound-traffic system-services ping
set security zones security-zone inner-vpn interfaces st0.1 host-inbound-traffic system-services ping
set security policies from-zone inner-trust to-zone inner-vpn policy inner-allow-out match source-address any
set security policies from-zone inner-trust to-zone inner-vpn policy inner-allow-out match destination-address any
set security policies from-zone inner-trust to-zone inner-vpn policy inner-allow-out match application any
set security policies from-zone inner-trust to-zone inner-vpn policy inner-allow-out then permit
set security policies from-zone inner-vpn to-zone inner-trust policy inner-allow-in match source-address any
set security policies from-zone inner-vpn to-zone inner-trust policy inner-allow-in match destination-address any
set security policies from-zone inner-vpn to-zone inner-trust policy inner-allow-in match application any
set security policies from-zone inner-vpn to-zone inner-trust policy inner-allow-in then permit
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match source-address SRX4700-201-inner-untrust
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match destination-address SRX4700-206-inner-untrust
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match application junos-ike
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match application junos-icmp-ping
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match application ESP
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out then permit
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match source-address SRX4700-206-inner-untrust
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match destination-address SRX4700-201-inner-untrust
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match application junos-ike
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match application junos-icmp-ping
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match application ESP
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in then permit
set security policies global policy final-deny match source-address any
set security policies global policy final-deny match destination-address any
set security policies global policy final-deny match application any
set security policies global policy final-deny then deny
set security key-manager profiles ppk-profile-1 static key-id ascii-text "<SNIP>"
set security key-manager profiles ppk-profile-1 static key ascii-text "<SNIP>"
set security macsec connectivity-association ca-outer-untrust-outer-untrust cipher-suite gcm-aes-xpn-256
set security macsec connectivity-association ca-outer-untrust-outer-untrust security-mode static-cak
set security macsec connectivity-association ca-outer-untrust-outer-untrust mka sak-rekey-interval 3600
set security macsec connectivity-association ca-outer-untrust-outer-untrust mka key-server-priority 255
set security macsec connectivity-association ca-outer-untrust-outer-untrust mka eapol-address lldp-multicast
set security macsec connectivity-association ca-outer-untrust-outer-untrust pre-shared-key ckn <SNIP>
set security macsec connectivity-association ca-outer-untrust-outer-untrust pre-shared-key cak "<SNIP>"
set security macsec connectivity-association ca-outer-trust-inner-untrust cipher-suite gcm-aes-xpn-256
set security macsec connectivity-association ca-outer-trust-inner-untrust security-mode static-cak
set security macsec connectivity-association ca-outer-trust-inner-untrust mka sak-rekey-interval 3600
set security macsec connectivity-association ca-outer-trust-inner-untrust mka key-server-priority 255
set security macsec connectivity-association ca-outer-trust-inner-untrust mka eapol-address lldp-multicast
set security macsec connectivity-association ca-outer-trust-inner-untrust pre-shared-key ckn <SNIP>
set security macsec connectivity-association ca-outer-trust-inner-untrust pre-shared-key cak "<SNIP>"
set security macsec connectivity-association ca-inner-untrust-outer-trust cipher-suite gcm-aes-xpn-256
set security macsec connectivity-association ca-inner-untrust-outer-trust security-mode static-cak
set security macsec connectivity-association ca-inner-untrust-outer-trust mka sak-rekey-interval 3600
set security macsec connectivity-association ca-inner-untrust-outer-trust mka key-server-priority 1
set security macsec connectivity-association ca-inner-untrust-outer-trust mka eapol-address lldp-multicast
set security macsec connectivity-association ca-inner-untrust-outer-trust pre-shared-key ckn <SNIP>
set security macsec connectivity-association ca-inner-untrust-outer-trust pre-shared-key cak "<SNIP>"
set security macsec interfaces et-1/0/0 unit 1061 connectivity-association ca-inner-untrust-outer-trust
set security macsec interfaces et-1/1/0 unit 1061 connectivity-association ca-outer-trust-inner-untrust
set security macsec interfaces et-1/1/0 unit 1062 connectivity-association ca-outer-untrust-outer-untrust
set security address-book global address SRX4700-201-inner-untrust 192.168.1.10/32
set security address-book global address SRX4700-206-inner-untrust 192.168.3.10/32
set security alg dns disable
set security alg ftp disable
set security alg msrpc disable
set security alg sunrpc disable
set security alg talk disable
set security alg tftp disable
set security alg pptp disable
set security flow drop-flow max-sessions 0
set security flow tcp-session strict-syn-check
set interfaces et-1/0/0 vlan-tagging
set interfaces et-1/0/0 mtu 9000
set interfaces et-1/0/0 unit 1060 description inner-trust
set interfaces et-1/0/0 unit 1060 vlan-id 1060
set interfaces et-1/0/0 unit 1060 family inet address 192.168.0.1/24
set interfaces et-1/0/0 unit 1061 description inner-untrust
set interfaces et-1/0/0 unit 1061 vlan-id 1061
set interfaces et-1/0/0 unit 1061 family inet address 192.168.1.10/24
set interfaces et-1/1/0 vlan-tagging
set interfaces et-1/1/0 mtu 9000
set interfaces et-1/1/0 unit 1061 description outer-trust
set interfaces et-1/1/0 unit 1061 vlan-id 1061
set interfaces et-1/1/0 unit 1061 family inet address 192.168.1.1/24
set interfaces et-1/1/0 unit 1062 description outer-untrust
set interfaces et-1/1/0 unit 1062 vlan-id 1062
set interfaces et-1/1/0 unit 1062 family inet address 192.168.2.1/24
set interfaces st0 unit 0 description outer-vpn
set interfaces st0 unit 0 family inet address 192.168.10.0/31
set interfaces st0 unit 1 description inner-vpn
set interfaces st0 unit 1 family inet address 192.168.10.2/31
set routing-instances vr-inner instance-type virtual-router
set routing-instances vr-inner routing-options static route 192.168.3.0/24 next-hop 192.168.1.1
set routing-instances vr-inner routing-options static route 192.168.4.0/24 next-hop st0.1
set routing-instances vr-inner interface et-1/0/0.1060
set routing-instances vr-inner interface et-1/0/0.1061
set routing-instances vr-inner interface st0.1
set routing-instances vr-outer instance-type virtual-router
set routing-instances vr-outer routing-options static route 192.168.3.0/24 next-hop st0.0
set routing-instances vr-outer interface et-1/1/0.1061
set routing-instances vr-outer interface et-1/1/0.1062
set routing-instances vr-outer interface st0.0
set applications application ESP protocol 50
```

### SRX4700-206

```plaintext
set chassis fpc 1 pic 0 port-profile B-1X400G-2X100G-2X50G
set chassis fpc 1 pic 1 port-profile B-1X400G-2X100G-2X50G
set security ike proposal ike-proposal-1 authentication-method pre-shared-keys
set security ike proposal ike-proposal-1 dh-group group20
set security ike proposal ike-proposal-1 encryption-algorithm aes-256-gcm
set security ike proposal ike-proposal-1 lifetime-seconds 28800
set security ike policy ike-policy-1 proposals ike-proposal-1
set security ike policy ike-policy-1 pre-shared-key ascii-text "<SNIP>"
set security ike gateway SRX4700-201-outer ike-policy ike-policy-1
set security ike gateway SRX4700-201-outer address 192.168.2.1
set security ike gateway SRX4700-201-outer dead-peer-detection
set security ike gateway SRX4700-201-outer external-interface et-1/1/0.1062
set security ike gateway SRX4700-201-outer local-address 192.168.2.2
set security ike gateway SRX4700-201-outer version v2-only
set security ike gateway SRX4700-201-outer ppk-profile ppk-profile-1
set security ike gateway SRX4700-201-inner ike-policy ike-policy-1
set security ike gateway SRX4700-201-inner address 192.168.1.10
set security ike gateway SRX4700-201-inner dead-peer-detection
set security ike gateway SRX4700-201-inner external-interface et-1/0/0.1063
set security ike gateway SRX4700-201-inner local-address 192.168.3.10
set security ike gateway SRX4700-201-inner version v2-only
set security ike gateway SRX4700-201-inner ppk-profile ppk-profile-1
set security ipsec proposal ipsec-proposal-1 extended-sequence-number
set security ipsec proposal ipsec-proposal-1 encryption-algorithm aes-256-gcm
set security ipsec proposal ipsec-proposal-1 lifetime-seconds 3600
set security ipsec policy ipsec-policy-1 perfect-forward-secrecy keys group20
set security ipsec policy ipsec-policy-1 proposals ipsec-proposal-1
set security ipsec vpn SRX4700-201-outer bind-interface st0.0
set security ipsec vpn SRX4700-201-outer ike gateway SRX4700-201-outer
set security ipsec vpn SRX4700-201-outer ike anti-replay-window-size 4096
set security ipsec vpn SRX4700-201-outer ike ipsec-policy ipsec-policy-1
set security ipsec vpn SRX4700-201-inner bind-interface st0.1
set security ipsec vpn SRX4700-201-inner ike gateway SRX4700-201-inner
set security ipsec vpn SRX4700-201-inner ike anti-replay-window-size 4096
set security ipsec vpn SRX4700-201-inner ike ipsec-policy ipsec-policy-1
set security zones security-zone outer-untrust interfaces et-1/1/0.1062 host-inbound-traffic system-services ping
set security zones security-zone outer-untrust interfaces et-1/1/0.1062 host-inbound-traffic system-services ike
set security zones security-zone outer-trust interfaces et-1/1/0.1063 host-inbound-traffic system-services ping
set security zones security-zone inner-trust interfaces et-1/0/0.1064 host-inbound-traffic system-services ping
set security zones security-zone inner-untrust interfaces et-1/0/0.1063 host-inbound-traffic system-services ping
set security zones security-zone inner-untrust interfaces et-1/0/0.1063 host-inbound-traffic system-services ike
set security zones security-zone outer-vpn interfaces st0.0 host-inbound-traffic system-services ping
set security zones security-zone inner-vpn interfaces st0.1 host-inbound-traffic system-services ping
set security policies from-zone inner-trust to-zone inner-vpn policy inner-allow-out match source-address any
set security policies from-zone inner-trust to-zone inner-vpn policy inner-allow-out match destination-address any
set security policies from-zone inner-trust to-zone inner-vpn policy inner-allow-out match application any
set security policies from-zone inner-trust to-zone inner-vpn policy inner-allow-out then permit
set security policies from-zone inner-vpn to-zone inner-trust policy inner-allow-in match source-address any
set security policies from-zone inner-vpn to-zone inner-trust policy inner-allow-in match destination-address any
set security policies from-zone inner-vpn to-zone inner-trust policy inner-allow-in match application any
set security policies from-zone inner-vpn to-zone inner-trust policy inner-allow-in then permit
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match source-address SRX4700-206-inner-untrust
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match destination-address SRX4700-201-inner-untrust
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match application junos-ike
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match application junos-icmp-ping
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out match application ESP
set security policies from-zone outer-trust to-zone outer-vpn policy inner-peer-allow-out then permit
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match source-address SRX4700-201-inner-untrust
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match destination-address SRX4700-206-inner-untrust
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match application junos-ike
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match application junos-icmp-ping
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in match application ESP
set security policies from-zone outer-vpn to-zone outer-trust policy inner-peer-allow-in then permit
set security policies global policy final-deny match source-address any
set security policies global policy final-deny match destination-address any
set security policies global policy final-deny match application any
set security policies global policy final-deny then deny
set security key-manager profiles ppk-profile-1 static key-id ascii-text "<SNIP>"
set security key-manager profiles ppk-profile-1 static key ascii-text "<SNIP>"
set security macsec connectivity-association ca-outer-untrust-outer-untrust cipher-suite gcm-aes-xpn-256
set security macsec connectivity-association ca-outer-untrust-outer-untrust security-mode static-cak
set security macsec connectivity-association ca-outer-untrust-outer-untrust mka sak-rekey-interval 3600
set security macsec connectivity-association ca-outer-untrust-outer-untrust mka key-server-priority 1
set security macsec connectivity-association ca-outer-untrust-outer-untrust mka eapol-address lldp-multicast
set security macsec connectivity-association ca-outer-untrust-outer-untrust pre-shared-key ckn <SNIP>
set security macsec connectivity-association ca-outer-untrust-outer-untrust pre-shared-key cak "<SNIP>"
set security macsec connectivity-association ca-outer-trust-inner-untrust cipher-suite gcm-aes-xpn-256
set security macsec connectivity-association ca-outer-trust-inner-untrust security-mode static-cak
set security macsec connectivity-association ca-outer-trust-inner-untrust mka sak-rekey-interval 3600
set security macsec connectivity-association ca-outer-trust-inner-untrust mka key-server-priority 255
set security macsec connectivity-association ca-outer-trust-inner-untrust mka eapol-address lldp-multicast
set security macsec connectivity-association ca-outer-trust-inner-untrust pre-shared-key ckn <SNIP>
set security macsec connectivity-association ca-outer-trust-inner-untrust pre-shared-key cak "<SNIP>"
set security macsec connectivity-association ca-inner-untrust-outer-trust cipher-suite gcm-aes-xpn-256
set security macsec connectivity-association ca-inner-untrust-outer-trust security-mode static-cak
set security macsec connectivity-association ca-inner-untrust-outer-trust mka sak-rekey-interval 3600
set security macsec connectivity-association ca-inner-untrust-outer-trust mka key-server-priority 1
set security macsec connectivity-association ca-inner-untrust-outer-trust mka eapol-address lldp-multicast
set security macsec connectivity-association ca-inner-untrust-outer-trust pre-shared-key ckn <SNIP>
set security macsec connectivity-association ca-inner-untrust-outer-trust pre-shared-key cak "<SNIP>"
set security macsec interfaces et-1/0/0 unit 1063 connectivity-association ca-inner-untrust-outer-trust
set security macsec interfaces et-1/1/0 unit 1062 connectivity-association ca-outer-untrust-outer-untrust
set security macsec interfaces et-1/1/0 unit 1063 connectivity-association ca-outer-trust-inner-untrust
set security address-book global address SRX4700-201-inner-untrust 192.168.1.10/32
set security address-book global address SRX4700-206-inner-untrust 192.168.3.10/32
set security alg dns disable
set security alg ftp disable
set security alg msrpc disable
set security alg sunrpc disable
set security alg talk disable
set security alg tftp disable
set security alg pptp disable
set security flow drop-flow max-sessions 0
set security flow tcp-session strict-syn-check
set interfaces et-1/0/0 vlan-tagging
set interfaces et-1/0/0 mtu 9000
set interfaces et-1/0/0 unit 1063 description inner-untrust
set interfaces et-1/0/0 unit 1063 vlan-id 1063
set interfaces et-1/0/0 unit 1063 family inet address 192.168.3.10/24
set interfaces et-1/0/0 unit 1064 description inner-trust
set interfaces et-1/0/0 unit 1064 vlan-id 1064
set interfaces et-1/0/0 unit 1064 family inet address 192.168.4.1/24
set interfaces et-1/1/0 vlan-tagging
set interfaces et-1/1/0 mtu 9000
set interfaces et-1/1/0 unit 1062 description outer-untrust
set interfaces et-1/1/0 unit 1062 vlan-id 1062
set interfaces et-1/1/0 unit 1062 family inet address 192.168.2.2/24
set interfaces et-1/1/0 unit 1063 description outer-trust
set interfaces et-1/1/0 unit 1063 vlan-id 1063
set interfaces et-1/1/0 unit 1063 family inet address 192.168.3.1/24
set interfaces st0 unit 0 description outer-vpn
set interfaces st0 unit 0 family inet address 192.168.10.1/31
set interfaces st0 unit 1 description inner-vpn
set interfaces st0 unit 1 family inet address 192.168.10.3/31
set routing-instances vr-inner instance-type virtual-router
set routing-instances vr-inner routing-options static route 192.168.0.0/24 next-hop st0.1
set routing-instances vr-inner routing-options static route 192.168.1.0/24 next-hop 192.168.3.1
set routing-instances vr-inner interface et-1/0/0.1063
set routing-instances vr-inner interface et-1/0/0.1064
set routing-instances vr-inner interface st0.1
set routing-instances vr-outer instance-type virtual-router
set routing-instances vr-outer routing-options static route 192.168.1.0/24 next-hop st0.0
set routing-instances vr-outer interface et-1/1/0.1062
set routing-instances vr-outer interface et-1/1/0.1063
set routing-instances vr-outer interface st0.0
set applications application ESP protocol 50
```

## Conclusion

The SRX4700 demonstrates that high-performance, multi-layer encryption no longer requires sacrificing throughput. By combining TRIO hardware acceleration, Inline IPsec, ESP service offload, and enhanced MACsec capabilities, the platform can efficiently handle IPsec-in-IPsec and IPsec-over-MACsec architectures at nearly 100 Gbps full duplex. The lab results confirm that even demanding elephant-flow and double encryption scenarios remain fully hardware offloaded, enabling secure, scalable designs for government, financial, research, and other security-sensitive environments without the traditional performance penalties.

## References

- [SRX4700 100Gbps Full Duplex IPsec tunnel](https://techpost.hpe.com/articles/srx4700-100gbps-full-duplex-ipsec-tunnel/article/): previous article on inline IPsec on the SRX4700
- [Quantum-safe IPsec VPN (Junos documentation)](https://networkingdocs.hpe.com/documentation/us/en/software/junos/vpn-ipsec/topics/topic-map/quantum-safe-ipsec-vpn.html): post-quantum preshared key (PPK) configuration
- [RFC 8784: Mixing Preshared Keys in the Internet Key Exchange Protocol Version 2 (IKEv2) for Post-quantum Security](https://www.rfc-editor.org/info/rfc8784/): the standard behind PPK key mixing
- [RFC 4303: IP Encapsulating Security Payload (ESP)](https://www.rfc-editor.org/info/rfc4303/): ESP, the IP protocol 50 traffic carried in the nested tunnels
- [HPE Juniper SRX firewall](https://www.hpe.com/cz/en/juniper-srx-firewall.html): product information
- [SRX VPN guide](https://networkingdocs.hpe.com/documentation/us/en/software/junos/vpn-ipsec/topics/topic-map/security-ipsec-vpn-configuration-overview.html): general IPsec VPN configuration reference

## Glossary

- **AES** — Advanced Encryption Standard
- **ALG** — Application Layer Gateway
- **CA** — Connectivity Association (MACsec)
- **CAK** — Connectivity Association Key (MACsec)
- **CHILD-SA** — CHILD Security Association (IPsec)
- **CKN** — Connectivity Association Key Name (MACsec)
- **CSfC** — Commercial Solutions for Classified
- **DH** — Diffie-Hellman
- **DPD** — Dead Peer Detection (IPsec)
- **EAPoL** — Extensible Authentication Protocol over LAN
- **ECDSA** — Elliptic Curve Digital Signature Algorithm
- **ECP** — Elliptic Curve Group modulo a Prime (Diffie-Hellman)
- **ESP** — Encapsulating Security Payload (IPsec)
- **GCM** — Galois/Counter Mode (AES)
- **ICMP** — Internet Control Message Protocol
- **IFD** — Interface Device (Physical Interface)
- **IFL** — Interface Logical (Logical Interface)
- **IKE** — Internet Key Exchange
- **IMIX** — Internet Mix Traffic Profile
- **IP** — Internet Protocol
- **IPsec** — Internet Protocol Security
- **L2** — Layer 2 (Data Link Layer)
- **L3** — Layer 3 (Network Layer)
- **LAN** — Local Area Network
- **LLDP** — Link Layer Discovery Protocol
- **MACsec** — Media Access Control Security (IEEE 802.1AE)
- **MKA** — MACsec Key Agreement
- **Mpps** — Million Packets Per Second
- **MTU** — Maximum Transmission Unit
- **MX** — Juniper MX Series Router
- **PFE** — Packet Forwarding Engine
- **PIC** — Physical Interface Card
- **PPS** — Packets Per Second
- **PPK** — Post-quantum Preshared Key
- **PQC** — Post-Quantum Cryptography
- **PSK** — Pre-Shared Key
- **PTX** — Juniper PTX Series Router
- **RSA** — Rivest-Shamir-Adleman (public-key cryptosystem)
- **SA** — Security Association
- **SAK** — Secure Association Key (MACsec)
- **SCI** — Secure Channel Identifier (MACsec)
- **SOF** — Services Offload (SRX)
- **SRX** — Juniper SRX Services Gateway
- **SYN** — Synchronize (TCP)
- **TCP** — Transmission Control Protocol
- **TRIO** — HPE Juniper TRIO Silicon (packet forwarding chipset)
- **UDP** — User Datagram Protocol
- **VLAN** — Virtual Local Area Network
- **VPN** — Virtual Private Network
- **VR** — Virtual Router
- **WAN** — Wide Area Network
- **XPN** — Extended Packet Numbering (MACsec)
- **YT** — YT family TRIO Silicon

## Acknowledgements

Thanks to Tim Carlens, Steven Jacques, and Laurent Paumelle for their valuable comments. Special thanks to David Roy for maintaining the TechPost site and handling the publishing tasks, and to the EMEA Proof of Concept team, in particular Matthijs Nagel, for kindly providing the necessary equipment and support. Finally, kudos to the HPE SRX engineering and product-line management teams for pushing the envelope.
