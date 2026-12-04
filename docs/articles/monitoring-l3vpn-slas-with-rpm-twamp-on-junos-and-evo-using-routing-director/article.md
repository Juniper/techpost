# Monitoring L3VPN SLAs with RPM TWAMP on Junos and EVO Using Routing Director

**Abhishek S Bagalad - 2026-12-04**

## Introduction

Provisioning an L3VPN proves that the configuration was accepted. It does not prove that the traffic inside the VPN meets its service level agreement (SLA). Latency, jitter and loss have to be measured continuously, inside each VPN's own VRF, to know whether the service is healthy.

This article shows how to do that with **RPM TWAMP** monitors in Juniper Routing Director (RD). These are native on-router probes: there is no Test Agent to deploy, and the monitors are built and collected from one place. The monitors are validated on seven site pairs across three live L3VPN services (4G backhaul, 5G backhaul and 5G fronthaul M-Plane) in the Metro Automation with Routing Director reference network. The devices involved are the ACX7024, ACX7100-48L, ACX7509 and MX304.

The same RD form drives Junos (MX) and Junos EVO (ACX), but the two operating systems react differently to one input, the sender interface. By the end of the article you will know how to:

- design one monitor per site pair and bind it to a single VPN;
- fill in the RD form and tag each monitor with its service instance;
- avoid the commit error that appears on Junos when an interface is chosen as the sender;
- read the configuration that RD pushes to each platform;
- prove that a monitor can detect a fault, not only that it reports healthy.

## Background

### RPM TWAMP

The Two-Way Active Measurement Protocol (TWAMP, RFC 5357) exchanges timestamped probes between a **sender** and a **reflector**. The sender computes round-trip time, jitter and loss from what comes back.

This article uses **TWAMP Light**, which skips the control-session negotiation and uses only a test session port. RPM is the native on-router measurement capability of Junos. An RD **RPM TWAMP** task configures the sender on the device over NETCONF and then collects the results.

### Where the probe goes

Each monitor pairs one sender with one reflector inside a VRF. The sender's **Routing instance** puts the probe into that VRF, so the probe follows the same forwarding path as the service's own traffic. The senders are the ACX routers in the access and aggregation tiers. The reflector is normally the MX304 service-edge gateway.

## Monitor design

The design is one RPM TWAMP monitor per site pair, each bound to a single L3VPN through its Routing instance. This way the result describes that VPN, not the underlay in general. Table 1 lists the three services and their monitors.

Table: Services, senders, reflectors and number of monitors

| Service | Senders | Reflector | Monitors |
| --- | --- | --- | --- |
| 4G backhaul L3VPN | Access nodes: ACX7100-48L (two) and ACX7024 | Service-edge gateway, MX304 | 3 |
| 5G backhaul L3VPN | Aggregation nodes: ACX7509 and ACX7100-48L | Service-edge gateway, MX304; for the aggregation-to-aggregation pair, an ACX7100-48L | 3 |
| 5G fronthaul M-Plane L3VPN | Access node, ACX7100-48L | Another access node | 1 |

Figure 1 shows the reference topology. The green paths are the L3VPN services over BGP-LU, which are the paths the TWAMP monitors measure. The access nodes (AN) sit on the left, the aggregation (AG) and core (CR) routers carry the traffic in the middle, and the service-edge gateway (SAG) is on the right. Read the figure from an access node to the service edge: each green path is one VPN, and a monitor on that path measures exactly what a customer's packets experience.

![Reference topology. The green paths are the L3VPN services over BGP-LU that the TWAMP monitors measure.](images/reference-topology-the-green-paths-are-the-l3vpn-services-ov-3713db.png)

## Configuring the monitors in Routing Director

### Task parameters

Create a Monitor, add an **RPM TWAMP** task and fill in the form. All seven monitors use the same values except the sender, the reflector and the Routing instance. Table 2 lists each field with the value used and the reason for it.

Table: RPM TWAMP task parameters and the reason for each value

| Field | Value | Why |
| --- | --- | --- |
| Senders | The device (for example an ACX7100-48L) | Pick the device, not an interface. See section 4.2. |
| Reflectors | `host=<reflector IP> port=862` | One test session port on every pair, so both ends agree. A mismatch fails as "Connection refused". |
| Time between requests (s) | 10 | One probe every 10 s gives three per 30 s collection window at negligible load. |
| Collection interval (s) | 30 | RD collects results from the device every 30 s. |
| Routing instance | The service VRF | Runs the probe in the VPN under test. |
| Device response timeout (s) | 200 | How long RD waits for the device to respond. |
| Data size / TTL / DSCP | 60 / 64 / empty | As configured on all seven monitors. Set a DSCP value to measure a specific forwarding class. |
| Control Session Port, Target Address | Not used | TWAMP Light needs no control session. |

Only the sender, the reflector and the Routing instance change from one monitor to the next. Keeping the timing values the same on every monitor means the results of different site pairs can be compared directly.

### Linking a monitor to its service instance

The Routing instance scopes the measurement to the VPN. To also associate the monitor with the service instance in RD, tag it manually:

1. Open the Monitor, then the gear icon, then **Metadata**, then **Tags**.
2. Add the tag `instance_id:<Service Instance name>`.
3. Save.

Repeat this for every monitor. The Tags column in the Monitors list then shows which monitors are linked.

## Junos versus Junos EVO

RD uses one RPM TWAMP plugin for both operating systems, so the form is the same, but the platforms do not accept every input. This matters in two places: the reflector and the sender.

**About the examples in this section.** The Junos EVO examples (ACX) come from the reference network in Figure 1. In that network, the MX304 service-edge gateway acts only as a reflector, so there is no MX sender to show. The Junos sender examples (Figure 2, Figure 3 and the Junos listing in section 4.5) were therefore captured in a separate lab, and that lab is not part of Figure 1. Its VRF, `SC3-VRF`, runs on six devices. At one end are the two WAN edge routers, an MX304 and an MX10004. At the other end are two leaf devices, Leaf1 and Leaf2. Two MX304 routers sit in the middle. The monitor runs from the MX304 WAN edge to the reflector at `10.43.30.2` on Leaf2, so its probes cross the whole VRF. The behavior shown is a property of Junos and does not depend on the lab.

### Enabling the reflector

The device that owns the reflector address must have the TWAMP responder enabled first. The responder is the part of the device that listens on the test session port and answers each probe; without it the sender gets no reply and the monitor fails with "Connection refused". The configuration hierarchy differs by operating system.

Junos EVO (ACX):

```
set services monitoring twamp server light
```

Junos (MX):

```
set services rpm twamp server light
```

The service-edge gateway is an MX304 running Junos, so it uses the second form. The ACX reflector in the aggregation-to-aggregation monitor uses the first.

### Choosing the sender: device or interface

The sender picker lists each device and, under it, its interfaces. You can select the device alone or a specific interface. Table 3 shows how each platform reacts.

Table: Sender selection on Junos EVO and Junos

| Platform | Device only | Device + interface |
| --- | --- | --- |
| Junos EVO (ACX) | Works | Works. No `destination-interface` is generated. A selected interface address can be written as the probe's `source-address` (section 4.5). |
| Junos (MX) | Works | Fails at commit unless the interface is an SI (service) interface. |

The cause is the shared plugin. RD cannot stop you selecting an interface on EVO, where no `destination-interface` is generated. It also cannot check on Junos that the interface is an SI interface, so the failure only appears at commit. The behavior is the same for TWAMP Light and managed TWAMP.

> **Rule of thumb:** Select the **device**, not an interface, as the sender on both Junos and Junos EVO, and set the **Routing instance** to the service VRF. On EVO, pick an interface address only when you need to set the probe's source address.

### The commit error

Figure 2 shows the Junos (MX304) sender picker with an interface (`ae0.4030`) selected instead of the device alone. This is the input that causes the error below.

![Junos (MX304) sender picker with an interface (ae0.4030) selected instead of the device alone.](images/junos-mx304-sender-picker-with-an-interface-ae0-4030-selecte-357370.png)

Selecting a non-SI interface on a Junos sender, as in Figure 2, produces the following event, and the configuration is not applied to the device:

```
{
  "label": "Router Config Error",
  "reason": "device config commit error, retrying: device returned error: netconf rpc [error] 'Only si interface is allowed under destination-interface of TWAMP client.'"
}
```

The `label` tells you the category: RD could not apply the configuration. The `reason` is the device's own NETCONF answer, and it names the rule that was broken: on classic Junos, only an SI interface is allowed as the destination interface of a TWAMP client. RD keeps retrying, so the event repeats until the monitor is edited. The fix is to change the sender back to the device alone. This is expected behavior of the current RPM TWAMP implementation on Junos, not a fault in RD or the device.

### An MX sender in practice

With the device selected on its own and the Routing instance set, an MX sender works with the same values as in section 3.1. Figure 3 shows an MX304 sender in a separate lab, targeting a reflector at `10.43.30.2` port 862 through the VRF `SC3-VRF`. The status line reads Healthy with no active events, which is the result to expect when the sender, the reflector and the VRF agree.

![RPM TWAMP monitor with an MX304 sender (on device): Healthy, no active events.](images/rpm-twamp-monitor-with-an-mx304-sender-on-device-healthy-no--8e9ef2.png)

### What RD pushes to the device

RD writes each monitor into a configuration group named `paa-dmgw-plugin-rpm_twamp-mmt-<id>` and applies it with `apply-groups`. Keeping the monitor in its own group separates it from the rest of the configuration, but it also means that a plain `show configuration services` does not show it. To see it, search the whole configuration:

```
show configuration | display set | match twamp
```

The hierarchies differ between the platforms. The two listings below show one monitor from each, in hierarchical form (`<id>` is the identifier RD generates). In both, the `control-connection` holds the settings for the TWAMP Light client, the `routing-instance` puts the probe in the VPN, and the `test-session` defines the probe itself: the target, the destination port, the packet size, the TTL and how often to send. `probe-count 1` with `probe-interval 10` means one probe every 10 seconds, matching the form in Table 2.

Junos (MX), VRF `SC3-VRF`:

```
groups paa-dmgw-plugin-rpm_twamp-mmt-<id> {
    services rpm twamp client control-connection dmgw-c<id> {
        control-type light;
        history-size 60;
        routing-instance SC3-VRF;
        test-session dmgw-s<id> {
            target-address 10.43.30.2;
            destination-port 862;
            data-size 60;
            ttl 64;
            probe-count 1;
            probe-interval 10;
        }
    }
}
apply-groups paa-dmgw-plugin-rpm_twamp-mmt-<id>;
```

Junos EVO (ACX), VRF `4G-MBH-L3VPN-1`:

```
groups paa-dmgw-plugin-rpm_twamp-mmt-<id> {
    services monitoring twamp client control-connection dmgw-c<id> {
        control-type light;
        routing-instance 4G-MBH-L3VPN-1;
        test-interval 10;
        test-session dmgw-s<id> {
            target 10.201.12.1;
            destination-port 862;
            source-address 10.201.1.1;
            data-size 60;
            ttl 64;
            probe-count 1;
            probe-interval 10;
            history-size 60;
        }
    }
}
apply-groups paa-dmgw-plugin-rpm_twamp-mmt-<id>;
```

Table 4 maps each RD form field to its place in the two configurations. The main differences are the name of the target keyword, where `history-size` is set, and the fact that Junos EVO writes a selected interface address as `source-address` whereas Junos does not write it.

Table: Where each RD field appears in the Junos and Junos EVO configuration

| RD field | Junos | Junos EVO |
| --- | --- | --- |
| Reflector host | `target-address` | `target` |
| Time between requests | `probe-interval` | `probe-interval` and `test-interval` |
| Selected interface address | Not written; a non-SI interface is rejected | `source-address` |
| Set by RD, not in the form | `probe-count 1`, `history-size 60` (control connection) | `probe-count 1`, `history-size 60` (test session) |

In practice the same RD form produces two different configurations. Use Table 4 when you compare what a monitor shows in RD with what you find on the device.

## Validation

### What a healthy monitor looks like

A healthy monitor shows **Healthy, no active events**, a green Events timeline and flat graphs. Figure 4 is a 15-minute view of the 4G backhaul monitor. Round-trip time sits between about 0.2 and 0.4 ms and loss stays at 0%. This steady picture is the baseline: any later change in the graphs or in the Events timeline is a real change in the service.

![A healthy 4G backhaul RPM TWAMP monitor: no active events, RTT low and steady, loss 0%](images/a-healthy-4g-backhaul-rpm-twamp-monitor-no-active-events-rtt-9baba7.png)

### Proving the monitor can fail

A monitor that has never been seen to fail proves little. To prove it can detect a fault, disable the sender's service sub-interface and watch the monitor react. This disables a real attachment circuit, so do it only in a lab or a maintenance window, and run `commit check` first:

```
set interfaces et-0/0/8 unit 2001 disable
```

The probe's source address, `10.201.1.1`, is configured on sub-interface `et-0/0/8.2001`, so disabling that sub-interface takes down the path the monitor measures.

With the sub-interface disabled, the probes can no longer leave the sender inside the VPN, so every probe is lost. The monitor raises the error **Loss has been reported**. The event rule (`loss_gt_0`) fires when loss is greater than 0, with no raise delay, and clears after one minute without loss.

Restoring the sub-interface (`delete interfaces et-0/0/8 unit 2001 disable`, then commit) clears the event. In this run the event was raised at 9:19:28 AM and cleared at 9:22:48 AM. Figure 5 shows the two-hour view: loss jumps to 100% while the sub-interface is disabled and returns to 0% after it is restored, while round-trip time stays low, and the "Loss has been reported" event shows its raise and clear times.

![The 4G backhaul monitor over two hours: loss jumps to 100% while the sub-interface is disabled and returns to 0% after it is restored. The "Loss has been reported" event shows its raise and clear times.](images/the-4g-backhaul-monitor-over-two-hours-loss-jumps-to-100-whi-eef117.png)

## Conclusion

RPM TWAMP monitors in Routing Director measure latency, jitter and loss inside each L3VPN's own VRF, with no Test Agent to deploy. One form drives both Junos and Junos EVO, so the practical work is to know the few places where the two differ.

**Key takeaways**

1. **Select the device, not an interface, as the sender.** It works on both platforms and avoids the Junos SI-interface commit error.
2. **Always set the Routing instance to the service VRF.** It scopes the measurement to the VPN.
3. **Enable the TWAMP responder on the reflector first**, using the hierarchy for its operating system.
4. **Use one test session port on every pair**, and tag every monitor with `instance_id`.
5. **Prove each monitor can fail** by disabling and restoring the sender's sub-interface.

**Limitations**

- The monitors were built and validated on seven site pairs in one reference network. Other topologies and software releases should be checked in the same way.
- With a probe every 10 seconds and a 30-second collection window, each result is based on about three probes, so very short outages may be averaged out.
- The DSCP field is empty on all seven monitors, so they measure the default forwarding class. Measuring a specific class needs a DSCP value.
- Linking a monitor to its service instance is a manual tag and must be repeated for every monitor.
- The fault test disables a real attachment circuit and belongs in a lab or maintenance window.

## References

- [Juniper Routing Director User Guide](https://www.juniper.net/documentation/us/en/software/juniper-routing-director2.9.0/user-guide/index.html), Active Assurance and RPM
- [RFC 5357, A Two-Way Active Measurement Protocol (TWAMP)](https://www.rfc-editor.org/rfc/rfc5357)

## Appendix A. Glossary

**TWAMP Light.** A two-way active measurement between a sender and a reflector that omits the control-session negotiation and uses only a test session port.

**VRF and Routing instance.** A VRF is a separate routing table that keeps one VPN's routes and traffic isolated. In Junos and in the RD form it is configured and selected as a routing instance.

**SI interface.** A Junos service interface. Classic Junos accepts only an SI interface as the destination interface of a TWAMP client, which is why selecting any other interface fails at commit.
