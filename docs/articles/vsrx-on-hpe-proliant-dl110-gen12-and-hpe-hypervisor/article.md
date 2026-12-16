# VSRX on HPE ProLiant DL110 Gen12 and HPE Hypervisor

**Karel Hendrych - 2026-12-07**

## Abstract

Virtual firewalls have found their way into real-life deployments for over a decade. The perception is that they are mostly appropriate for smaller deployments in terms of capacity and scale, whether mini-PC or front-end protection for applications hosted in cloud environments. That’s not the case with scaled-up HPE Juniper Networking vSRX. This TechPost article discusses deploying scaled-up vSRX on modern, telco-grade HPE ProLiant DL110 Gen12 server utilizing HPE Hypervisor Stack for a complete end-to-end solution from HPE.

![Max Throughput illustration](images/max-throughput-illustration-e25af4.png)

## Introduction

In previous TechPosts, vSRX was discussed in the context of deployment on small PCs ([vSRX on mini-PC](https://techpost.hpe.com/articles/vsrx-on-mini-pc-with-linux-kvm/article)) and fine-tuned for industrial-grade applications ([Industrial SRX mk1](https://techpost.hpe.com/articles/industrial-srx-mk1-project-taco/article)). While these TechPosts placed less emphasis on performance, they developed concepts applicable to server deployments and have served as a solid foundation for engineers using vSRX on [Linux/KVM](https://networkingdocs.hpe.com/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html).

To take things a step further, this TechPost will discuss a complete server-based deployment on the new (2026) [HPE ProLiant DL110 Gen12](https://www.hpe.com/us/en/resource-library.video.hpe-proliant-compute-dl110-gen12-product-video-tour.ddff4d37-5700-48cd-aea1-f48d26677d43.html?media-id=video.preview-digital-twins.v100005817.html) compute platform. This server was fitted with two front-facing dual-port 100GE NICs (4 x 100GE) in addition to eight embedded 10/25GE ports (two quad-port NICs). The software stack is [HPE HVM Hypervisor](https://docs.morpheusdata.com/en/9.1/getting_started/installation/hvm_host_prep.html), part of the [VME/Morpheus solution](https://www.hpe.com/int/en/products/software/morpheus-software.html)—in other words, a complete full-stack, cross-HPE business unit solution.

## The Goal

The aim of this TechPost, which is the first in a short series, is to conduct a set of synthetic tests of vSRX running on DL110 in the following areas:

- Measure best-case UDP firewall forwarding for frame sizes of 78, 750, 1500 bytes, and IMIX. Measurements also include single-session performance, latency, and performance across NIC port combinations.
- Measure TCP performance using sustained HTTP transactions of 1 kB and 64 kB lengths, covering connection setup and session maintenance.
- Run both the UDP and HTTP tests with different vSRX PFE (Packet Forwarding Engine) sizes (different vSRX flavors), specifically 4, 8, 16, and 30 PFE Flow threads. In addition, a specific test will be performed using CPU cores and their hyperthreaded siblings: 8 cores + 8 threads (8C+8T) and 15 cores + 15 threads (15C+15T).
- Confirm vSRX stability on given software and hardware stack (ConnectX-6 SR-IOV Virtual Function).
- Record power consumption for tested vSRX flavors with and without traffic.

> Sidenote – the first data set is intentionally synthetic. It should be relatively easy to reproduce and provide a useful starting point for testing specific use cases. If you use these figures without first confirming they can be reproduced in your environment, allow for sufficient headroom, as results may vary across software versions and other changing factors.

## Inventory and Discussion

### DL110

[DL110 Gen12 QuickSpecs](https://www.hpe.com/us/en/collaterals/collateral.a50009248enw.html)

**Foundation hardware inventory of tested configuration:**

CPU: 40C/80T [Intel Xeon 6716P-B](https://www.intel.com/content/www/us/en/products/sku/242908/intel-xeon-6716pb-processor-160m-cache-2-50-ghz/specifications.html),

Memory: 128 GB (4 x 32 GB RDIMM at 6400 MHz),

Storage: 2 x NVMe 480 GB SSD,

NICs:

- 2 x quad port Intel E825 10/25GE (eight ports, embedded)
- 2 x HPE P25962-001 ConnectX-6 Dx dual port 100GE (in PCIe 5.0 slots 1 and 2)

NIC bus addresses and Linux device identifiers:

```plaintext
lshw -C net -businfo
Bus info          Device           Class          Description
=============================================================
pci@0000:13:00.0  eno1np0          network        Ethernet Connection E825-C for SFP
pci@0000:13:00.1  eno1np1          network        Ethernet Connection E825-C for SFP
pci@0000:13:00.2  eno1np2          network        Ethernet Connection E825-C for SFP
pci@0000:13:00.3  eno1np3          network        Ethernet Connection E825-C for SFP
pci@0000:1b:00.0  eno2np0          network        Ethernet Connection E825-C for SFP
pci@0000:1b:00.1  eno2np1          network        Ethernet Connection E825-C for SFP
pci@0000:1b:00.2  eno2np2          network        Ethernet Connection E825-C for SFP
pci@0000:1b:00.3  eno2np3          network        Ethernet Connection E825-C for SFP
pci@0000:23:00.0  ens1f0np0        network        MT2892 Family [ConnectX-6 Dx]
pci@0000:23:00.1  ens1f1np1        network        MT2892 Family [ConnectX-6 Dx]
pci@0000:6c:00.0  ens2f0np0        network        MT2892 Family [ConnectX-6 Dx]
pci@0000:6c:00.1  ens2f1np1        network        MT2892 Family [ConnectX-6 Dx]
```

The ConnectX-6 NICs are PCIe 4.0 x16 devices installed in PCIe 5.0 slots, so the link runs at 16GT/s (each command lists both ports of one NIC):

```plaintext
lspci -vv -s 6c:00 | grep LnkSta:
                LnkSta: Speed 16GT/s, Width x16
                LnkSta: Speed 16GT/s, Width x16

lspci -vv -s 23:00 | grep LnkSta:
                LnkSta: Speed 16GT/s, Width x16
                LnkSta: Speed 16GT/s, Width x16
```

**Firmware:**

- System ROM: U77 v1.60
- ConnectX-6 Dx: 22.49.1014

**BIOS Settings:**

The DL110’s BIOS was left at its factory-default settings, with the Power Efficient Compute workload profile selected, primarily to support reproducibility.

> Sidenote – selecting a workload profile such as IO Throughput produced no observable performance improvement.

### HVM Hypervisor

HPE HVM hosts are servers that run [HVM OS](https://docs.morpheusdata.com/en/9.1/getting_started/installation/hvm_host_prep.html) and provide the hypervisor layer managed by [HPE Morpheus Software](https://www.hpe.com/int/en/products/software/morpheus-software.html) stack. The hypervisor is derived from the Ubuntu LTS distribution ([getting started documentation](https://docs.morpheusdata.com/en/9.1/getting_started/getting_started.html)). This TechPost is not intended to provide a step-by-step guide for configuring the software stack through its GUI or API. Instead, it focuses solely on performance, using manual, low-level settings to establish a foundation that can be adapted to different software stacks.

**Foundation software versions:**

```plaintext
apt show qemu-system-x86
Version: 1:8.2.2+ds-0ubuntu1.18
apt show linux-image-generic
Version: 6.8.0-149.149
apt show intel-microcode
Version: 3.20260210.0ubuntu0.24.04.1
```

**Linux kernel tunables:**

Some of the Linux kernel parameters in */etc/default/grub* are covered [in the previous TechPost](https://community.networking.hpe.com/blogs/karel-hendrych/2025/05/22/industrial-srx-mk1-project-taco). They are used, in part, to dedicate the upper 36 cores and their thread siblings to vSRX (32 pinned to the VM, 4 spare). The relaxed security settings assume that the same administrator manages both the vSRX firewall and the compute host, and the environment is not multi-tenant, given the resource demands of a scaled-up vSRX deployment. The IOMMU setting is related to enabling SR-IOV on the ConnectX-6 NICs used for performance evaluation:

```plaintext
GRUB_CMDLINE_LINUX_DEFAULT="isolcpus=4-39,44-79 rcu_nocbs=4-39,44-79 irqaffinity=2-3 mitigations=off apparmor=0 audit=0 nosoftlockup nmi_watchdog=0 default_hugepagesz=1GB hugepagesz=1G hugepages=112 transparent_hugepage=never intel_iommu=on iommu=pt"
```

> Sidenote – Junos 26.2R1 vSRX supports [selected Intel NICs](https://networkingdocs.hpe.com/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/concept/security-vsrx-system-requirement-with-kvm.html) with PCI-passthrough.

**SR-IOV and startup script:**

The following startup script at */root/scripts/startup.sh* enables the Performance CPU frequency scaling governor, configures SR-IOV by creating one Virtual Function (VF) per NIC port, and starts the vSRX VM. The script leaves VLAN tagging to the vSRX VM (*ip link set* with either no VLAN or VLAN 0, which the script uses for readability):

```plaintext
#!/bin/bash
cpupower frequency-set -g performance

echo 1 > /sys/devices/pci0000:6b/0000:6b:02.0/0000:6c:00.1/sriov_numvfs
echo 1 > /sys/devices/pci0000:6b/0000:6b:02.0/0000:6c:00.0/sriov_numvfs
echo 1 > /sys/devices/pci0000:22/0000:22:02.0/0000:23:00.1/sriov_numvfs
echo 1 > /sys/devices/pci0000:22/0000:22:02.0/0000:23:00.0/sriov_numvfs
sleep 1
ip link set ens1f0np0 vf 0 mac 88:e9:a4:df:8c:a0 vlan 0 trust on
ip link set ens1f1np1 vf 0 mac 88:e9:a4:df:8c:a1 vlan 0 trust on
ip link set ens2f0np0 vf 0 mac 88:e9:a4:df:7c:a2 vlan 0 trust on
ip link set ens2f1np1 vf 0 mac 88:e9:a4:df:7c:a3 vlan 0 trust on
ip link set ens1f0np0 up
ip link set ens1f1np1 up
ip link set ens2f0np0 up
ip link set ens2f1np1 up

while true; do
  virsh start 03-vsrx-64c-112g && break
  sleep 5
done
```

Applied as a cron *@reboot* action as described in the previous articles:

```plaintext
crontab -l
# m h  dom mon dow   command
@reboot /root/scripts/startup.sh
```

The following SR-IOV PCI identifiers and corresponding Linux devices are visible when the vSRX, which is otherwise started by the script, is powered down:

```plaintext
lshw -C net -businfo
Bus info          Device           Class          Description
=============================================================
<SNIP>
pci@0000:23:00.0  ens1f0np0        network        MT2892 Family [ConnectX-6 Dx]
pci@0000:23:00.1  ens1f1np1        network        MT2892 Family [ConnectX-6 Dx]
pci@0000:23:00.2  ens1f0v0         network        ConnectX Family mlx5Gen Virtual Function
pci@0000:23:01.2  ens1f1v0         network        ConnectX Family mlx5Gen Virtual Function
pci@0000:6c:00.0  ens2f0np0        network        MT2892 Family [ConnectX-6 Dx]
pci@0000:6c:00.1  ens2f1np1        network        MT2892 Family [ConnectX-6 Dx]
pci@0000:6c:00.2  ens2f0v0         network        ConnectX Family mlx5Gen Virtual Function
pci@0000:6c:01.2  ens2f1v0         network        ConnectX Family mlx5Gen Virtual Function
```

### vSRX Firewall

The selected software version is 26.4B1, the first beta release from the 26.4 code train. This is expected to be generally available by the end of 2026. This version was chosen because it allows the vSRX CPU layout to be adjusted from within the vSRX instance. The background to CPU allocation is as follows:

- RE (Routing Engine) — Junos 26.4 reverses a change introduced in Junos 25.2, which deprecated manual selection of the number of RE cores in favor of automatic allocation (see the “[*Default CPU Core Allocation*](https://networkingdocs.hpe.com/documentation/us/en/software/vsrx/vsrx-consolidated-user-guide/vsrx-aws/topics/concept/security-vsrx-feature-support.html)”).

- PFE Flow threads — the core processing components of vSRX firewalls. Prior to Junos 26.4, their number was determined automatically based on several factors, including:

- The VM’s total CPU allocation. Although the VM can start with up to 64 cores, only 32 cores are supported as of 26.4B1 (discussed later).
- The number of cores assigned to the RE, which is allocated automatically (1–4 cores, depending on VM size) or selected manually.
- NIC/vNIC Receive Side Scaling (RSS) load balancing capabilities — specifically, whether the number of available queues is sufficient for the expected number of Flow threads when using hardware RSS (HW-RSS), with software RSS (SW-RSS) as a fallback.
- When SW-RSS is enabled, either manually or automatically, the number of SW-RSS I/O threads depends on the number of available NIC queues, up to a maximum of eight threads. By default, SW-RSS assigns one I/O thread for every four Flow threads. One use case for explicitly enabling SW-RSS is load balancing MPLS-labeled traffic, where some NICs do not support it (e.g., the older Intel 82599).
- Whether specialized features, such as [*dedicated-offload-cpu*](https://networkingdocs.hpe.com/documentation/us/en/software/junos/high-availability/topics/topic-map/bfd.html) for handling critical control-path traffic, were enabled.

In Junos 26.4, administrators can configure the number of Flow threads explicitly and pin them to specific cores using a bitmask. This provides flexibility beyond rigid VM templates, which may place vCPUs alongside their hyperthreaded siblings or across NUMA boundaries. Administrators who know how the vSRX vCPUs map to the host’s CPUs can adjust the layout within the vSRX instance. When SW-RSS is enabled, Junos 26.4 also supports pinning the I/O threads to specific CPUs using a bitmask.

As a benefit of this increased flexibility, administrators can easily adjust the size of the PFE layout for one-off testing. Previously, this required changing the VM template or using multiple VM copies. Now, a simple configuration change and reboot are enough to apply a new VM layout, as demonstrated later.

> Sidenote – as of Junos 26.4B1, a 32-core VM requires a 32-core license, even if its internal layout uses fewer CPU resources. All functions, including the RE and SW-RSS, count toward the licensed core total. For example, the 32-core license would be used for a 30C PFE instance with 2 cores allocated to the RE.

### Testers

Two testers were used:

- Stateless UDP throughput testing was performed using a Keysight IxNetwork XM100GE4QSFP28+ENH 4-port 100GE card running software version SW10.00.2312.4.
- Stateful TCP testing used four dual-port 100GE Keysight BreakingPoint Cloudstorm cards (CS100GE2Q28NG) running software version 10.0.100030036.

## Testbed Setup

### Logical Topology

The testbed layout uses a simple topology, with the testers positioned as next hops from the vSRX’s perspective for the client and server prefixes. Notably, each vSRX interface carries a pair of client and server VLANs, using VLAN tagging on the vSRX VM side. An HPE Juniper QFX10K switch was used to interconnect the tester and server ports. The setup is not intended to measure best-case latency; rather, the measured latency indicates how heavily the vSRX was loaded. The following logical topology drawing shows the details, including the mappings of vSRX interfaces to SR-IOV VFs on the respective Physical Functions (PFs, or NIC ports), and the corresponding PCI bus identifiers used in the vSRX VM’s libvirt XML:

![Logical testbed layout](images/logical-testbed-layout-283c0a.png)

### vSRX VM Layout

The setup uses a single vSRX VM. The PFE size is configured at boot time based on the configuration in Junos. The VM is allocated 64 cores (32 physical cores and 32 hyperthreaded siblings) and 112 GB of RAM (matching host huge page count), the maximum supported amount intended to support large session scaling (41,943,040 sessions). However, as only 32-core vSRX are currently supported across all vSRX functions (RE, SW-RSS, Flow, etc.), the vSRX instance does not use all of its assigned resources. This design was chosen for demonstration purposes and to simplify testing.

The vSRX VM’s CPU resources are aligned with those of the hypervisor host as follows:

![vSRX VM CPU core pinning](images/vsrx-vm-cpu-core-pinning-edbde9.png)

> Sidenote – for some use cases, such as scaling IPsec VPNs, more CPU cores may need to be allocated to the RE, which reduces the cores available for PFE functions on a VM limited to 32 cores. For example, four RE cores would leave 28 cores available for PFE functions.

The following infographic shows the CPU-core layout for each tested vSRX flavor, where two cores are allocated to the RE (set explicitly, see vSRX Junos Configuration). It illustrates how the VM’s CPUs within the 64-core VM relate to the VM-to-hypervisor CPU pinning shown in the preceding diagram:

![Individual vSRX flavors PFE Flow threads layouts](images/individual-vsrx-flavors-pfe-flow-threads-layouts-727952.png)

Let’s explain how the bitmask used to select CPU cores within the vSRX is derived, specifically for pinning Flow threads in the 8C+8T and 15C+15T vSRX flavors:

![Calculating the CPU pinning bitmask for vSRX using hyperthreaded siblings](images/calculating-the-cpu-pinning-bitmask-for-vsrx-using-hyperthre-cf5229.png)

The complete libvirt XML configuration is provided in [Appendix 1](https://techpost.hpe.com/articles/vsrx-on-hpe-proliant-dl110-gen12-and-hpe-hypervisor/article/#appendix-1-vsrx-vm-configuration).

Here are two CPU utilization examples from the host OS perspective showing the result of CPU pinning for the 30C and 15C+15T PFE VMs by using the *htop* tool. By design, the vSRX DPDK Poll Mode Driver (PMD) keeps the isolated cores at 100% utilization to support low-latency operation:

![30C PFE - Flow threads - aligning to host cores 10-39, 8-9 allocated to the RE](images/30c-pfe-flow-threads-aligning-to-host-cores-10-39-8-9-alloca-2f7f41.png)

![15C+15T PFE, alignment to cores 10-24 and HT siblings 50-64, RE remains on cores 8-9](images/15c-15t-pfe-alignment-to-cores-10-24-and-ht-siblings-50-64-r-1ea86f.png)

### vSRX Junos Configuration

Let’s examine the vSRX configuration, focusing on features specific to Junos 26.4. These include the ability to configure the number of Flow threads, set a CPU-pinning bitmask from within the vSRX VM, plus the re-introduced ability to set the number of RE cores. The complete vSRX configuration is provided in [Appendix 2](https://techpost.hpe.com/articles/vsrx-on-hpe-proliant-dl110-gen12-and-hpe-hypervisor/article/#appendix-2-vsrx-junos-configuration).

Because the vSRX VM uses 64 cores, the automatic RE resource allocation mechanism assigns four cores to the RE in all tested VM layouts. The following configuration explicitly assigns two RE cores:

```plaintext
set security forwarding-options resource-manager cpu re 2
```

To check the current RE core settings (the Next-settings are applied after reboot):

```plaintext
show security forwarding-options resource-manager settings

Owner         Type                     Current settings      Next settings
RE            CPU core number          2                     2
<SNIP>
```

Junos groups can be used to select a layout by applying the group for the desired vSRX flavor with *apply-groups*, such as the *30C* layout. The following configuration sets the number of Flow threads and, in the relevant groups, the pinning bitmask for a hyperthreaded vSRX:

```plaintext
set groups 30c security forwarding-options receive-side-scaling flow-threads flow-thread-number 30
set groups 16c security forwarding-options receive-side-scaling flow-threads flow-thread-number 16
set groups 8c security forwarding-options receive-side-scaling flow-threads flow-thread-number 8
set groups 4c security forwarding-options receive-side-scaling flow-threads flow-thread-number 4
set groups 8c8t security forwarding-options receive-side-scaling flow-threads flow-thread-cpu-mask 0x3fc000003fc
set groups 15c15t security forwarding-options receive-side-scaling flow-threads flow-thread-cpu-mask 0x1FFFC0001FFFC

set apply-groups 30c
```

By inference, no bitmask is required for the 4C, 8C, 16C and 30C configurations because those cores are allocated directly after the RE cores and the native cores are listed first in the vCPU mapping.

To validate the current settings with the 30 Flow threads configured above:

```plaintext
show security forwarding-options resource-manager status

Resource manager details:
    vCPU number for IO threads: 0
    vCPU list for IO threads: none
    vCPU number for flow threads: 30
    vCPU list for flow threads: 2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31
    Dedicated resources for logging: Disabled
```

The output above confirms that HW-RSS is in use because the number of I/O threads is 0. To check the specific NIC’s HW-RSS capabilities, use the following command:

```plaintext
request pfe execute target fwdd command "show nic config port 0" | match queues

Max possible RX queues: 1024
Number of configured RX queues: 30
Max possible TX queues: 1024
Number of configured TX queues: 30
```

> Sidenote – request pfe execute is a hidden command.

To improve core-load-balancing entropy, the following NIC setting ([documentation](https://networkingdocs.hpe.com/documentation/us/en/software/junos/high-availability/topics/concept/multinode-high-availability-vsrx-instances.html)) is used in this TechPost.

```plaintext
set security forwarding-options receive-side-scaling nic-rss hash five-tuple
```

After a reboot, the NIC RSS hash value shown below changed from 3 (Layer 3) to 5 (five-tuple):

```plaintext
show security forwarding-options resource-manager settings

Owner         Type                     Current settings      Next settings
<SNIP>
NICRSS_Q      NICRSS hash              5                     5
```

Interface configuration:

```plaintext
set interfaces ge-0/0/0 vlan-tagging
set interfaces ge-0/0/0 unit 1040 vlan-id 1040
set interfaces ge-0/0/0 unit 1040 family inet address 100.64.40.10/24
set interfaces ge-0/0/0 unit 1050 vlan-id 1050
set interfaces ge-0/0/0 unit 1050 family inet address 100.64.50.10/24
set interfaces ge-0/0/1 vlan-tagging
set interfaces ge-0/0/1 unit 1041 vlan-id 1041
set interfaces ge-0/0/1 unit 1041 family inet address 100.64.41.10/24
set interfaces ge-0/0/1 unit 1051 vlan-id 1051
set interfaces ge-0/0/1 unit 1051 family inet address 100.64.51.10/24
set interfaces ge-0/0/2 vlan-tagging
set interfaces ge-0/0/2 unit 1042 vlan-id 1042
set interfaces ge-0/0/2 unit 1042 family inet address 100.64.42.10/24
set interfaces ge-0/0/2 unit 1052 vlan-id 1052
set interfaces ge-0/0/2 unit 1052 family inet address 100.64.52.10/24
set interfaces ge-0/0/3 vlan-tagging
set interfaces ge-0/0/3 unit 1043 vlan-id 1043
set interfaces ge-0/0/3 unit 1043 family inet address 100.64.43.10/24
set interfaces ge-0/0/3 unit 1053 vlan-id 1053
set interfaces ge-0/0/3 unit 1053 family inet address 100.64.53.10/24
```

Interface binding to custom VR and routing reflecting the depicted topology:

```plaintext
set routing-instances vr instance-type virtual-router
set routing-instances vr routing-options static route 1.0.0.0/16 next-hop 100.64.50.2
set routing-instances vr routing-options static route 1.1.0.0/16 next-hop 100.64.51.2
set routing-instances vr routing-options static route 1.2.0.0/16 next-hop 100.64.52.2
set routing-instances vr routing-options static route 1.3.0.0/16 next-hop 100.64.53.2
set routing-instances vr routing-options static route 1.10.0.0/16 next-hop 100.64.50.1
set routing-instances vr routing-options static route 1.11.0.0/16 next-hop 100.64.51.1
set routing-instances vr routing-options static route 1.12.0.0/16 next-hop 100.64.52.1
set routing-instances vr routing-options static route 1.13.0.0/16 next-hop 100.64.53.1
set routing-instances vr routing-options static route 10.0.0.0/16 next-hop 100.64.40.2
set routing-instances vr routing-options static route 10.1.0.0/16 next-hop 100.64.41.2
set routing-instances vr routing-options static route 10.2.0.0/16 next-hop 100.64.42.2
set routing-instances vr routing-options static route 10.3.0.0/16 next-hop 100.64.43.2
set routing-instances vr routing-options static route 10.10.0.0/16 next-hop 100.64.40.1
set routing-instances vr routing-options static route 10.11.0.0/16 next-hop 100.64.41.1
set routing-instances vr routing-options static route 10.12.0.0/16 next-hop 100.64.42.1
set routing-instances vr routing-options static route 10.13.0.0/16 next-hop 100.64.43.1
set routing-instances vr interface ge-0/0/0.1040
set routing-instances vr interface ge-0/0/0.1050
set routing-instances vr interface ge-0/0/1.1041
set routing-instances vr interface ge-0/0/1.1051
set routing-instances vr interface ge-0/0/2.1042
set routing-instances vr interface ge-0/0/2.1052
set routing-instances vr interface ge-0/0/3.1043
set routing-instances vr interface ge-0/0/3.1053
```

For the synthetic tests, all interfaces were assigned to a single zone named *all*. In practice, there is little observable difference between assigning the interfaces to one or more zones:

```plaintext
set security zones security-zone all host-inbound-traffic system-services ping
set security zones security-zone all interfaces ge-0/0/0.1040
set security zones security-zone all interfaces ge-0/0/0.1050
set security zones security-zone all interfaces ge-0/0/1.1041
set security zones security-zone all interfaces ge-0/0/1.1051
set security zones security-zone all interfaces ge-0/0/2.1042
set security zones security-zone all interfaces ge-0/0/2.1052
set security zones security-zone all interfaces ge-0/0/3.1043
set security zones security-zone all interfaces ge-0/0/3.1053
```

The security policy permits all traffic and includes a custom UDP application that extends the default UDP timeout from 60 seconds to 30 minutes, avoiding new connection setups during testing:

```plaintext
set applications application UDP-30m term 1 protocol udp
set applications application UDP-30m term 1 inactivity-timeout 1800

set security policies global policy permit-udp match source-address any
set security policies global policy permit-udp match destination-address any
set security policies global policy permit-udp match application UDP-30m
set security policies global policy permit-udp then permit

set security policies global policy permit match source-address any
set security policies global policy permit match destination-address any
set security policies global policy permit match application any
set security policies global policy permit then permit
```

Finally, basic Flow tuning in terms of disabling ALGs, drop-flow, and enabling strict SYN-checks for TCP testing:

```plaintext
set security alg dns disable
set security alg ftp disable
set security alg h323 disable
set security alg mgcp disable
set security alg msrpc disable
set security alg sunrpc disable
set security alg rtsp disable
set security alg sccp disable
set security alg sip disable
set security alg talk disable
set security alg tftp disable
set security alg pptp disable
set security flow drop-flow max-sessions 0
set security flow tcp-session strict-syn-check
```

## Test Results – Summary

TL;DR: The following table summarizes UDP IMIX forwarding and TCP 1 kB HTTP transaction performance across the tested vSRX flavors. The next section covers the test criteria and additional results, including performance across different packet sizes and how to interpret the results.

> Sidenote – in some cases, higher packet rates can be achieved by using one port on each of two NICs instead of the four ports used for data points in the summary (covered in the detailed test results).

![UDP IMIX and TCP 1 kB performance summary](images/udp-imix-and-tcp-1-kb-performance-summary-68b66a.png)

> Sidenote – traditional IMIX can be more of a worst-case traffic pattern. In our experience, for example the mobile traffic mix typically delivers twice the bandwidth at the IMIX packet rate.

For large 1500-byte UDP packets, throughput approached 350 Gbps at Layer 2 (and exceeded it at Layer 1), close to the system’s total 100GE I/O capacity of 400 Gbps. Exceeding 250 Gbps with 64 kB TCP transactions is also a notable result:

![1500-byte UDP and TCP 64 kB performance summary](images/1500-byte-udp-and-tcp-64-kb-performance-summary-a59026.png)

The 1500-byte Layer 2 throughput of 345.6 Gbps on 30C corresponds to a Layer 1 throughput of 350.2 Gbps, as shown on the IxNetwork tester gauge:

![Maximum measured 1500-byte throughput](images/maximum-measured-1500-byte-throughput-5d2f50.png)

As expected, the largest vSRX flavor delivers the best power efficiency, measured in watts per 10 Gbps IMIX:

![Performance with power consumption dimension](images/performance-with-power-consumption-dimension-17ac3b.png)

## Test Results – Details

### Test Settings and Criteria

For UDP, Gbps denotes Layer 2 throughput, and loss tolerance was 0.001%. Multi-session throughput is measured across 16,384 bidirectional UDP sessions using an IMIX packet-size ratio of 7:4:1 (78:570:1500 bytes); the 78-byte IMIX component differs slightly from the standard 64-byte size because of the added tester signature. A single 100GE interface with one client/server VLAN pair carries traffic across 4,096 sessions, and four such interfaces are assigned to the vSRX VM. The streams were configured with both the UDP source and destination ports set to 1024, and the UDP payload consisted of randomized data. Latency includes switching and serves primarily as a relative indicator of test intensity. Baseline latency is 30 us, measured with 78-byte packets at 1 Mpps in a single session on a 4-core vSRX using the store-and-forward measurement method.

For TCP, Gbps also denotes Layer 2 throughput. Transactions Per Second (TPS) denotes the TCP connection rate for 64 kB and 1 kB HTTP GET transactions (one HTTP transaction within one TCP connection). HTTP GET transactions used randomized payload sizes of 57,916 bytes for the 65,536-byte transaction and 135 bytes for the 1,024-byte transaction. TCP was configured for three connection-setup retries. Loss tolerance for TCP was 0.01%.

The baseline power consumption was 161 W (with no vSRX running) after the HVM operating system had booted with the performance CPU governor enabled, under the specified ambient conditions and configuration. Only one power supply was connected. Power readings were taken from the iLO power-supply status screen. Idle power in the captured data refers to the power consumption of the specified vSRX flavor when no traffic is passing through it. The CPU cores to which the vSRX PFE threads were pinned ran at 2,900 MHz (all-core turbo) across all tested vSRX flavors.

### UDP Multi-session Performance

Table: UDP throughput (Gbps, L2) by vSRX PFE size and frame size – cores only

| Frame size (B) | 4C | 8C | 16C | 30C |
|:-|:-|:-|:-|:-|
| 78 | 4.6 | 8.2 | 16.2 | 25.0 |
| 750 | 44.4 | 79.2 | 148.8 | 228.0 |
| 1500 | 86.4 | 158.4 | 283.2 | 345.6 |
| IMIX | 21.4 | 38.2 | 73.0 | 115.8 |

Table: UDP packet rate (Mpps) by vSRX PFE size and frame size – cores only

| Frame size (B) | 4C | 8C | 16C | 30C |
|:-|:-|:-|:-|:-|
| 78 | 7.4 | 13.2 | 26.0 | 40.0 |
| 750 | 7.4 | 13.2 | 24.8 | 38.0 |
| 1500 | 7.2 | 13.2 | 23.6 | 28.8 |
| IMIX | 7.4 | 13.2 | 25.2 | 40.0 |

Interpretation – performance does not scale linearly when moving from 16C to 30C, unlike with the smaller flavors.

Table: UDP throughput (Gbps, L2) by vSRX PFE size and frame size – cores + threads

| Frame size (B) | 8C+8T | 15C+15T |
|:-|:-|:-|
| 78 | 11.0 | 19.7 |
| 750 | 103.2 | 168.0 |
| 1500 | 196.8 | 307.2 |
| IMIX | 49.8 | 83.4 |

Table: UDP packet rate (Mpps) by vSRX PFE size and frame size – cores + threads

| Frame size (B) | 8C+8T | 15C+15T |
|:-|:-|:-|
| 78 | 17.6 | 31.6 |
| 750 | 17.2 | 28.0 |
| 1500 | 16.4 | 25.6 |
| IMIX | 17.2 | 28.8 |

Interpretation – use of hyperthreading is beneficial in terms of overall throughput.

### UDP Single session

Table: UDP single-session performance by vSRX PFE size and frame size – cores only

| PFE size | Frame size (B) | Gbps | Mpps | Avg latency (us) |
|:-|:-|:-|:-|:-|
| 4C | 78 | 1.0 | 1.7 | 35 |
| 4C | 750 | 14.4 | 2.4 | 28 |
| 4C | 1500 | 28.8 | 2.4 | 30 |
| 4C | IMIX | 6.7 | 2.3 | 25 |
| 16C | 78 | 1.1 | 1.8 | 33 |
| 16C | 750 | 14.4 | 2.4 | 30 |
| 16C | 1500 | 28.8 | 2.4 | 31 |
| 16C | IMIX | 6.9 | 2.4 | 28 |

Interpretation – the lower Mpps rate with small frames is somewhat unexpected and may be related to the internals of vector processing. Only the 4C and 16C among the cores-only flavors were tested, because single-session performance depends on a single core and PFE size impacted the performance minimally.

Table: UDP single-session performance by vSRX PFE size and frame size – cores + threads

| PFE size | Frame size (B) | Gbps | Mpps | Avg latency (us) |
|:-|:-|:-|:-|:-|
| 8C+8T | 78 | 1.0 | 1.6 | 40 |
| 8C+8T | 750 | 10.8 | 1.8 | 40 |
| 8C+8T | 1500 | 20.4 | 1.7 | 36 |
| 8C+8T | IMIX | 4.9 | 1.7 | 31 |

Interpretation – lower single-session performance with hyperthreading is expected, a penalty for overall better throughput.

### UDP Latency

Table: UDP average latency (us) by vSRX PFE size and frame size – cores only

| Frame size (B) | 4C | 8C | 16C | 30C |
|:-|:-|:-|:-|:-|
| 78 | 69 | 66 | 78 | 67 |
| 750 | 78 | 74 | 83 | 76 |
| 1500 | 74 | 75 | 101 | 95 |
| IMIX | 72 | 66 | 93 | 75 |

Table: UDP average latency (us) by vSRX PFE size and frame size – cores + threads

| Frame size (B) | 8C+8T | 15C+15T |
|:-|:-|:-|
| 78 | 110 | 103 |
| 750 | 100 | 95 |
| 1500 | 113 | 106 |
| IMIX | 96 | 91 |

Interpretation – higher latency with hyperthreading is expected and is the trade-off for improved overall throughput.

### UDP Packet Rates – Interface Combinations

Table: UDP throughput and CPU load of 30C vSRX by NIC port configuration

| NIC port configuration | Frame size (B) | Gbps (L2) | Mpps | CPU % |
|:-|:-|:-|:-|:-|
| 1 port | 78 | 28.0 | 45.0 | 91 |
| 1 port | 750 | 96.0 | 16.0 | 38 |
| 1 port | 1500 | 98.4 | 8.2 | 20 |
| 1 port | IMIX | 94.1 | 32.5 | 68 |
| 1 NIC - 2 ports | 78 | 19.3 | 31.0 | 80 |
| 1 NIC - 2 ports | 750 | 144.0 | 24.0 | 64 |
| 1 NIC - 2 ports | 1500 | 196.8 | 16.4 | 46 |
| 1 NIC - 2 ports | IMIX | 104.3 | 36.0 | 88 |
| 2 NICs - 1 port each | 78 | 28.0 | 45.0 | 96 |
| 2 NICs - 1 port each | 750 | 192.0 | 32.0 | 81 |
| 2 NICs - 1 port each | 1500 | 196.8 | 16.4 | 45 |
| 2 NICs - 1 port each | IMIX | 121.6 | 42.0 | 95 |

Interpretation – for 78-byte frames, a single port and one port on each of the two NICs both reached 45.0 Mpps, outperforming all four ports (40.0 Mpps in Multi-session Performance). Using both ports of a single NIC was the slowest case (31.0 Mpps). Larger frames benefit from additional ports, as throughput is then limited by port bandwidth rather than packet rate. IMIX benefits from two ports across NICs: one port on each of the two NICs delivered the highest rate (42.0 Mpps, 121.6 Gbps), compared with 36.0 Mpps for both ports of one NIC and 32.5 Mpps for a single port. CPU load (%) is averaged across all CPU cores; in some cases, CPU is not the bottleneck.

### TCP Performance

Transactions per second (TPS; 1 kTPS = 1,000 TPS) denotes the HTTP GET transaction rate for 64 kB and 1 kB transactions. Throughput depends on both transaction size and transaction rate. Mpps also depends on TCP behavior and the test traffic mix: payload packets contribute to packet rate, as do packets used for connection setup and teardown and TCP acknowledgments.

Table: TCP HTTP GET performance by vSRX PFE size and transaction size – cores only

| PFE size | Transaction length (kB) | kTPS | Gbps (L2) | Mpps |
|:-|:-|:-|:-|:-|
| 4C | 1 | 100 | 1.1 | 0.9 |
| 4C | 64 | 75 | 38.0 | 3.9 |
| 8C | 1 | 250 | 2.7 | 2.2 |
| 8C | 64 | 150 | 75.8 | 7.8 |
| 16C | 1 | 350 | 3.8 | 3.1 |
| 16C | 64 | 300 | 151.7 | 15.6 |
| 30C | 1 | 800 | 8.8 | 7.2 |
| 30C | 64 | 500 | 252.8 | 26.0 |

Table: TCP HTTP GET performance by vSRX PFE size and transaction size – cores + threads

| PFE size | Transaction length (kB) | kTPS | Gbps (L2) | Mpps |
|:-|:-|:-|:-|:-|
| 8C+8T | 1 | 300 | 3.3 | 2.7 |
| 8C+8T | 64 | 200 | 101.0 | 10.4 |
| 15C+15T | 1 | 750 | 8.2 | 6.8 |
| 15C+15T | 64 | 350 | 177.0 | 18.2 |

Interpretation – hyperthreading is very efficient for the relatively low-packet-rate task of handling short TCP connections, as shown by 15C+15T achieving 750 kTPS—close to the 800 kTPS achieved by 30C. In general, TCP 1 kB scales superlinearly between 4C and 8C and 64 kB nearly linearly with additional cores (a hypothesis: more parallel threads make better use of CPU cache for the lower Mpps 1 kB test), whereas high Mpps UDP scaling is less than linear. The 16C result for 1 kB transactions is lower than the trend suggests (21.9 kTPS per core versus 31.3 at 8C); it wasn’t investigated further.

### Power Consumption

Table: IMIX throughput per core and power efficiency by vSRX PFE size – cores only

| PFE size | IMIX Gbps (L2) | Physical PFE cores | IMIX Gbps per PFE core | Full-load power (W) | Power per 10 Gbps (W) |
|:-|:-|:-|:-|:-|:-|
| 4C | 21.4 | 4 | 5.35 | 205 | 95.8 |
| 8C | 38.2 | 8 | 4.78 | 222 | 58.1 |
| 16C | 73.0 | 16 | 4.56 | 253 | 34.7 |
| 30C | 115.8 | 30 | 3.86 | 313 | 27.0 |

Table: IMIX throughput per core and power efficiency by vSRX PFE size – cores + threads

| PFE size | IMIX Gbps (L2) | Physical PFE cores | IMIX Gbps per PFE core | Full-load power (W) | Power per 10 Gbps (W) |
|:-|:-|:-|:-|:-|:-|
| 8C+8T | 49.8 | 8 | 6.23 | 240 | 48.2 |
| 15C+15T | 83.4 | 15 | 5.56 | 266 | 31.9 |

Table: Server power consumption by vSRX PFE size – cores only

| PFE size | Idle (W) | IMIX full load (W) |
|:-|:-|:-|
| 4C | 172 | 205 |
| 8C | 180 | 222 |
| 16C | 198 | 253 |
| 30C | 245 | 313 |

Table: Server power consumption by vSRX PFE size – cores + threads

| PFE size | Idle (W) | IMIX full load (W) |
|:-|:-|:-|
| 8C+8T | 192 | 240 |
| 15C+15T | 215 | 266 |

Interpretation – because vSRX uses a DPDK-based architecture, it continues to consume power while idle due to the operation of the DPDK PMD drivers. Traffic adds load on memory operations, the PCI bus, and the NICs. Measured as total server power per 10 Gbps of IMIX at full load, 4C needs 95.8 W, compared with 27.0 W for 30C, due to the server’s baseline power being spread over less traffic.

### Stability Test

The following vSRX and tester captures are from a run lasting 48 hours on the 30C PFE flavor. They show a maximum achievable packet rate of 7.2 Mpps per port (28.8 Mpps total), corresponding to the bandwidth of 345.6 Gbps (~43 GB/s) with 1,500-byte packets and with 0.000% packet loss. Overall, nearly 7.5 PB of data across nearly 5 trillion packets were transferred:

![IxNetwork screenshot showing 0.000% packet loss, packet counts, and data volume in bytes](images/ixnetwork-screenshot-showing-0-000-packet-loss-packet-counts-e008f9.png)

![Junos monitor interface traffic output with packet counters closely aligning with those shown in the IxNetwork screenshot](images/junos-monitor-interface-traffic-output-with-packet-counters--5d48be.png)

## Appendix 1 – vSRX VM configuration

The following is a sample libvirt XML configuration from the HVM OS. One notable difference from previous vSRX articles is the use of a scaled-up CPU and memory configuration, along with SR-IOV. In the *hostdev* section, each VF is referenced by its PCI bus identifier, for example, the VF0 on *ens1f0np0*:

```plaintext
<source>
        <address domain='0x0000' bus='0x23' slot='0x00' function='0x2'/>
</source>
```

Complete libvirt XML configuration:

```plaintext
<domain type='kvm' id='2'>
  <name>03-vsrx-64c-112g</name>
  <memory unit='KiB'>117440512</memory>
  <currentMemory unit='KiB'>117440512</currentMemory>
  <memoryBacking>
    <hugepages>
      <page size='1048576' unit='KiB'/>
    </hugepages>
    <nosharepages/>
    <locked/>
  </memoryBacking>
  <vcpu placement='static'>64</vcpu>
  <cputune>
    <vcpupin vcpu='0' cpuset='8'/>
    <vcpupin vcpu='1' cpuset='9'/>
    <vcpupin vcpu='2' cpuset='10'/>
    <vcpupin vcpu='3' cpuset='11'/>
    <vcpupin vcpu='4' cpuset='12'/>
    <vcpupin vcpu='5' cpuset='13'/>
    <vcpupin vcpu='6' cpuset='14'/>
    <vcpupin vcpu='7' cpuset='15'/>
    <vcpupin vcpu='8' cpuset='16'/>
    <vcpupin vcpu='9' cpuset='17'/>
    <vcpupin vcpu='10' cpuset='18'/>
    <vcpupin vcpu='11' cpuset='19'/>
    <vcpupin vcpu='12' cpuset='20'/>
    <vcpupin vcpu='13' cpuset='21'/>
    <vcpupin vcpu='14' cpuset='22'/>
    <vcpupin vcpu='15' cpuset='23'/>
    <vcpupin vcpu='16' cpuset='24'/>
    <vcpupin vcpu='17' cpuset='25'/>
    <vcpupin vcpu='18' cpuset='26'/>
    <vcpupin vcpu='19' cpuset='27'/>
    <vcpupin vcpu='20' cpuset='28'/>
    <vcpupin vcpu='21' cpuset='29'/>
    <vcpupin vcpu='22' cpuset='30'/>
    <vcpupin vcpu='23' cpuset='31'/>
    <vcpupin vcpu='24' cpuset='32'/>
    <vcpupin vcpu='25' cpuset='33'/>
    <vcpupin vcpu='26' cpuset='34'/>
    <vcpupin vcpu='27' cpuset='35'/>
    <vcpupin vcpu='28' cpuset='36'/>
    <vcpupin vcpu='29' cpuset='37'/>
    <vcpupin vcpu='30' cpuset='38'/>
    <vcpupin vcpu='31' cpuset='39'/>
    <vcpupin vcpu='32' cpuset='48'/>
    <vcpupin vcpu='33' cpuset='49'/>
    <vcpupin vcpu='34' cpuset='50'/>
    <vcpupin vcpu='35' cpuset='51'/>
    <vcpupin vcpu='36' cpuset='52'/>
    <vcpupin vcpu='37' cpuset='53'/>
    <vcpupin vcpu='38' cpuset='54'/>
    <vcpupin vcpu='39' cpuset='55'/>
    <vcpupin vcpu='40' cpuset='56'/>
    <vcpupin vcpu='41' cpuset='57'/>
    <vcpupin vcpu='42' cpuset='58'/>
    <vcpupin vcpu='43' cpuset='59'/>
    <vcpupin vcpu='44' cpuset='60'/>
    <vcpupin vcpu='45' cpuset='61'/>
    <vcpupin vcpu='46' cpuset='62'/>
    <vcpupin vcpu='47' cpuset='63'/>
    <vcpupin vcpu='48' cpuset='64'/>
    <vcpupin vcpu='49' cpuset='65'/>
    <vcpupin vcpu='50' cpuset='66'/>
    <vcpupin vcpu='51' cpuset='67'/>
    <vcpupin vcpu='52' cpuset='68'/>
    <vcpupin vcpu='53' cpuset='69'/>
    <vcpupin vcpu='54' cpuset='70'/>
    <vcpupin vcpu='55' cpuset='71'/>
    <vcpupin vcpu='56' cpuset='72'/>
    <vcpupin vcpu='57' cpuset='73'/>
    <vcpupin vcpu='58' cpuset='74'/>
    <vcpupin vcpu='59' cpuset='75'/>
    <vcpupin vcpu='60' cpuset='76'/>
    <vcpupin vcpu='61' cpuset='77'/>
    <vcpupin vcpu='62' cpuset='78'/>
    <vcpupin vcpu='63' cpuset='79'/>
    <emulatorpin cpuset='3'/>
  </cputune>
  <resource>
    <partition>/machine</partition>
  </resource>
  <os>
    <type arch='x86_64' machine='pc-i440fx-5.2'>hvm</type>
    <boot dev='hd'/>
  </os>
  <features>
    <acpi/>
    <apic/>
  </features>
  <cpu mode='host-passthrough' check='none' migratable='off'/>
  <clock offset='utc'>
    <timer name='hpet' present='yes'/>
  </clock>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <pm>
    <suspend-to-mem enabled='no'/>
    <suspend-to-disk enabled='no'/>
  </pm>
  <devices>
    <emulator>/usr/bin/kvm</emulator>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/03-vsrx-64c-112g.qcow2' index='1'/>
      <backingStore/>
      <target dev='vda' bus='virtio'/>
      <alias name='virtio-disk0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x06' function='0x0'/>
    </disk>
    <controller type='pci' index='0' model='pci-root'>
      <alias name='pci.0'/>
    </controller>
    <controller type='usb' index='0' model='piix3-uhci'>
      <alias name='usb'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x01' function='0x2'/>
    </controller>
    <controller type='ide' index='0'>
      <alias name='ide'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x01' function='0x1'/>
    </controller>
    <interface type='bridge'>
      <mac address='52:54:00:68:da:5c'/>
      <source network='Management' portid='3ad5e5a2-2474-48a2-844d-b9556b628c95' bridge='mgmt'/>
      <virtualport type='openvswitch'>
        <parameters interfaceid='783ea6e4-56e4-430b-a155-2f80555492b8'/>
      </virtualport>
      <target dev='vnet1'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
    <serial type='pty'>
      <source path='/dev/pts/0'/>
      <target type='isa-serial' port='0'>
        <model name='isa-serial'/>
      </target>
      <alias name='serial0'/>
    </serial>
    <console type='pty' tty='/dev/pts/0'>
      <source path='/dev/pts/0'/>
      <target type='serial' port='0'/>
      <alias name='serial0'/>
    </console>
    <input type='mouse' bus='ps2'>
      <alias name='input0'/>
    </input>
    <input type='keyboard' bus='ps2'>
      <alias name='input1'/>
    </input>
    <graphics type='vnc' port='5900' autoport='yes' listen='127.0.0.1'>
      <listen type='address' address='127.0.0.1'/>
    </graphics>
    <audio id='1' type='none'/>
    <video>
      <model type='cirrus' vram='16384' heads='1' primary='yes'/>
      <alias name='video0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x0'/>
    </video>
    <hostdev mode='subsystem' type='pci' managed='yes'>
      <driver name='vfio'/>
      <source>
        <address domain='0x0000' bus='0x23' slot='0x00' function='0x2'/>
      </source>
      <alias name='hostdev0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x04' function='0x0'/>
    </hostdev>
    <hostdev mode='subsystem' type='pci' managed='yes'>
      <driver name='vfio'/>
      <source>
        <address domain='0x0000' bus='0x23' slot='0x01' function='0x2'/>
      </source>
      <alias name='hostdev1'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x09' function='0x0'/>
    </hostdev>
    <hostdev mode='subsystem' type='pci' managed='yes'>
      <driver name='vfio'/>
      <source>
        <address domain='0x0000' bus='0x6c' slot='0x00' function='0x2'/>
      </source>
      <alias name='hostdev2'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x0b' function='0x0'/>
    </hostdev>
    <hostdev mode='subsystem' type='pci' managed='yes'>
      <driver name='vfio'/>
      <source>
        <address domain='0x0000' bus='0x6c' slot='0x01' function='0x2'/>
      </source>
      <alias name='hostdev3'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x0d' function='0x0'/>
    </hostdev>
    <memballoon model='virtio'>
      <alias name='balloon0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x08' function='0x0'/>
    </memballoon>
    <rng model='virtio'>
      <backend model='random'>/dev/urandom</backend>
      <alias name='rng0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x05' function='0x0'/>
    </rng>
  </devices>
  <seclabel type='dynamic' model='dac' relabel='yes'>
    <label>+64055:+994</label>
    <imagelabel>+64055:+994</imagelabel>
  </seclabel>
</domain>
```

## Appendix 2 – vSRX Junos configuration

```plaintext
set groups 15c15t security forwarding-options receive-side-scaling flow-threads flow-thread-cpu-mask 0x1FFFC0001FFFC
set groups 8c8t security forwarding-options receive-side-scaling flow-threads flow-thread-cpu-mask 0x3fc000003fc
set groups 4c security forwarding-options receive-side-scaling flow-threads flow-thread-number 4
set groups 8c security forwarding-options receive-side-scaling flow-threads flow-thread-number 8
set groups 16c security forwarding-options receive-side-scaling flow-threads flow-thread-number 16
set groups 30c security forwarding-options receive-side-scaling flow-threads flow-thread-number 30
set apply-groups 30c

set security zones security-zone all host-inbound-traffic system-services ping
set security zones security-zone all interfaces ge-0/0/0.1040
set security zones security-zone all interfaces ge-0/0/0.1050
set security zones security-zone all interfaces ge-0/0/1.1041
set security zones security-zone all interfaces ge-0/0/1.1051
set security zones security-zone all interfaces ge-0/0/2.1042
set security zones security-zone all interfaces ge-0/0/2.1052
set security zones security-zone all interfaces ge-0/0/3.1043
set security zones security-zone all interfaces ge-0/0/3.1053
set security policies global policy permit-udp match source-address any
set security policies global policy permit-udp match destination-address any
set security policies global policy permit-udp match application UDP-30m
set security policies global policy permit-udp then permit
set security policies global policy permit match source-address any
set security policies global policy permit match destination-address any
set security policies global policy permit match application any
set security policies global policy permit then permit
set security alg dns disable
set security alg ftp disable
set security alg h323 disable
set security alg mgcp disable
set security alg msrpc disable
set security alg sunrpc disable
set security alg rtsp disable
set security alg sccp disable
set security alg sip disable
set security alg talk disable
set security alg tftp disable
set security alg pptp disable
set security forwarding-options receive-side-scaling nic-rss hash five-tuple
set security forwarding-options resource-manager cpu re 2
set security flow drop-flow max-sessions 0
set security flow tcp-session strict-syn-check
set interfaces ge-0/0/0 vlan-tagging
set interfaces ge-0/0/0 unit 1040 vlan-id 1040
set interfaces ge-0/0/0 unit 1040 family inet address 100.64.40.10/24
set interfaces ge-0/0/0 unit 1050 vlan-id 1050
set interfaces ge-0/0/0 unit 1050 family inet address 100.64.50.10/24
set interfaces ge-0/0/1 vlan-tagging
set interfaces ge-0/0/1 unit 1041 vlan-id 1041
set interfaces ge-0/0/1 unit 1041 family inet address 100.64.41.10/24
set interfaces ge-0/0/1 unit 1051 vlan-id 1051
set interfaces ge-0/0/1 unit 1051 family inet address 100.64.51.10/24
set interfaces ge-0/0/2 vlan-tagging
set interfaces ge-0/0/2 unit 1042 vlan-id 1042
set interfaces ge-0/0/2 unit 1042 family inet address 100.64.42.10/24
set interfaces ge-0/0/2 unit 1052 vlan-id 1052
set interfaces ge-0/0/2 unit 1052 family inet address 100.64.52.10/24
set interfaces ge-0/0/3 vlan-tagging
set interfaces ge-0/0/3 unit 1043 vlan-id 1043
set interfaces ge-0/0/3 unit 1043 family inet address 100.64.43.10/24
set interfaces ge-0/0/3 unit 1053 vlan-id 1053
set interfaces ge-0/0/3 unit 1053 family inet address 100.64.53.10/24
set interfaces fxp0 unit 0 family inet address 192.168.234.20/24
set routing-instances vr instance-type virtual-router
set routing-instances vr routing-options static route 1.0.0.0/16 next-hop 100.64.50.2
set routing-instances vr routing-options static route 1.1.0.0/16 next-hop 100.64.51.2
set routing-instances vr routing-options static route 1.2.0.0/16 next-hop 100.64.52.2
set routing-instances vr routing-options static route 1.3.0.0/16 next-hop 100.64.53.2
set routing-instances vr routing-options static route 1.10.0.0/16 next-hop 100.64.50.1
set routing-instances vr routing-options static route 1.11.0.0/16 next-hop 100.64.51.1
set routing-instances vr routing-options static route 1.12.0.0/16 next-hop 100.64.52.1
set routing-instances vr routing-options static route 1.13.0.0/16 next-hop 100.64.53.1
set routing-instances vr routing-options static route 10.0.0.0/16 next-hop 100.64.40.2
set routing-instances vr routing-options static route 10.1.0.0/16 next-hop 100.64.41.2
set routing-instances vr routing-options static route 10.2.0.0/16 next-hop 100.64.42.2
set routing-instances vr routing-options static route 10.3.0.0/16 next-hop 100.64.43.2
set routing-instances vr routing-options static route 10.10.0.0/16 next-hop 100.64.40.1
set routing-instances vr routing-options static route 10.11.0.0/16 next-hop 100.64.41.1
set routing-instances vr routing-options static route 10.12.0.0/16 next-hop 100.64.42.1
set routing-instances vr routing-options static route 10.13.0.0/16 next-hop 100.64.43.1
set routing-instances vr interface ge-0/0/0.1040
set routing-instances vr interface ge-0/0/0.1050
set routing-instances vr interface ge-0/0/1.1041
set routing-instances vr interface ge-0/0/1.1051
set routing-instances vr interface ge-0/0/2.1042
set routing-instances vr interface ge-0/0/2.1052
set routing-instances vr interface ge-0/0/3.1043
set routing-instances vr interface ge-0/0/3.1053
set applications application UDP-30m term 1 protocol udp
set applications application UDP-30m term 1 inactivity-timeout 1800
```

## Conclusion

This TechPost shows that a scaled-up vSRX 26.4B1 deployment on an HPE ProLiant DL110 Gen12 with the HPE HVM Hypervisor and ConnectX-6 SR-IOV delivers stable performance, scaling well for UDP up to 16 Flow threads. TCP scaled less evenly across flavors: 1 kB transactions scaled superlinearly from 4C to 8C but dipped per core at 16C, while 64 kB scaled nearly linearly. With 30 Flow threads, UDP throughput reached 345.6 Gbps with 1500-byte frames and 115.8 Gbps with IMIX. TCP performance peaked at 800 kTPS for 1 kB transactions and 500 kTPS (252.8 Gbps) for 64 kB transactions.

Hyperthreading increased overall throughput: the 8C+8T configuration reached 49.8 Gbps IMIX, compared with 38.2 Gbps for 8C. This gain came with higher latency and lower single-session performance. Most small-packet performance was achievable with a single port, or with one port on each of the two 100GE NICs. Full-load power ranged from 205 W to 313 W, with the largest flavor delivering the best power efficiency.

Because results may vary across software versions, treat them as a reproducible baseline and allow for headroom when sizing.

## References

Sources cited in this article and further reading:

- [vSRX on mini-PC with Linux KVM (Karel Hendrych, HPE Community)](https://techpost.hpe.com/articles/vsrx-on-mini-pc-with-linux-kvm/article)
- [Industrial SRX mk1 – Project Taco (Karel Hendrych, HPE Community)](https://techpost.hpe.com/articles/industrial-srx-mk1-project-taco/article)
- [HPE ProLiant DL110 Gen12 QuickSpecs](https://www.hpe.com/us/en/collaterals/collateral.a50009248enw.html)
- [Intel Xeon 6716P-B processor specifications](https://www.intel.com/content/www/us/en/products/sku/242908/intel-xeon-6716pb-processor-160m-cache-2-50-ghz/specifications.html)
- [HPE Morpheus Software](https://www.hpe.com/int/en/products/software/morpheus-software.html)
- [HVM host preparation, Morpheus documentation](https://docs.morpheusdata.com/en/9.1/getting_started/installation/hvm_host_prep.html)
- [Getting started, Morpheus documentation](https://docs.morpheusdata.com/en/9.1/getting_started/getting_started.html)
- [vSRX Virtual Firewall system requirements with KVM, HPE Juniper Networking](https://networkingdocs.hpe.com/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/concept/security-vsrx-system-requirement-with-kvm.html)
- [Default CPU core allocation, vSRX feature support, HPE Juniper Networking](https://networkingdocs.hpe.com/documentation/us/en/software/vsrx/vsrx-consolidated-user-guide/vsrx-aws/topics/concept/security-vsrx-feature-support.html)
- [Bidirectional Forwarding Detection (BFD) and dedicated-offload-cpu, HPE Juniper Networking](https://networkingdocs.hpe.com/documentation/us/en/software/junos/high-availability/topics/topic-map/bfd.html)
- [Install vSRX Virtual Firewall with KVM, HPE Juniper Networking](https://networkingdocs.hpe.com/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/task/security-vsrx-with-kvm-installing.html)
- [Multinode High Availability for vSRX instances (NIC RSS hash setting), HPE Juniper Networking](https://networkingdocs.hpe.com/documentation/us/en/software/junos/high-availability/topics/concept/multinode-high-availability-vsrx-instances.html)
- [Understand vSRX Virtual Firewall with KVM, Juniper Networks](https://www.juniper.net/documentation/us/en/software/vsrx/vsrx-consolidated-deployment-guide/vsrx-kvm/topics/concept/security-vsrx-kvm-understanding.html)

## Glossary

- **ALG**: Application Layer Gateway; a firewall function that inspects and adjusts application protocols such as FTP or SIP.
- **CPS**: Connections Per Second; the rate at which new TCP connections are established.
- **DPDK**: Data Plane Development Kit; a set of libraries for fast user-space packet processing.
- **Flow thread**: A PFE thread that performs vSRX session and packet processing.
- **GT/s**: Gigatransfers per second; the PCIe signaling rate per lane.
- **HVM**: HPE’s KVM-based hypervisor and host OS, managed by HPE Morpheus Software as part of the VME/Morpheus solution.
- **Hugepages**: Linux large memory pages that reduce address-translation overhead for VMs and packet processing.
- **Hyperthreading (HT)**: Intel technology that exposes two logical threads per physical core. The second thread is the core’s HT sibling.
- **IMIX**: Internet Mix; a traffic profile of mixed packet sizes. Here the ratio is 7:4:1 for 78:570:1500 bytes.
- **iLO**: HPE Integrated Lights-Out; the server management controller.
- **IOMMU**: Input-Output Memory Management Unit; hardware that isolates and maps device DMA.
- **KVM / libvirt**: Linux kernel-based virtual machine hypervisor and the management toolkit and XML format used to define VMs.
- **L1 throughput**: Throughput measured at Layer 1, including Ethernet preamble and inter-frame gap in addition to L2 frames.
- **L2 throughput**: Throughput measured at Layer 2, including Ethernet headers.
- **MPLS**: Multiprotocol Label Switching; a label-based forwarding technology.
- **Mpps**: Million packets per second.
- **NIC**: Network Interface Card.
- **NIC RSS hash**: The packet fields (for example the five-tuple) a NIC uses to spread traffic across receive queues.
- **NUMA**: Non-Uniform Memory Access; a memory architecture in which access time depends on CPU-to-memory locality.
- **NVMe**: Non-Volatile Memory Express; a protocol for fast SSD access over PCIe.
- **PCIe**: Peripheral Component Interconnect Express; the high-speed serial bus used by NICs and NVMe drives.
- **PF / VF**: Physical Function (the NIC port) and Virtual Function (a lightweight virtual NIC created from it via SR-IOV).
- **PFE**: Packet Forwarding Engine; the vSRX data plane.
- **PMD**: Poll Mode Driver; a DPDK driver that polls the NIC continuously.
- **QFX**: HPE Juniper Networking QFX series switches; a QFX10K interconnected the testers and the server.
- **RDIMM**: Registered DIMM; server memory module with a register buffering address and command signals.
- **RE**: Junos Routing Engine; the vSRX control plane.
- **RSS (HW-RSS / SW-RSS)**: Receive Side Scaling; distributes incoming traffic across CPU cores, either in NIC hardware or in software using I/O threads.
- **SR-IOV**: Single Root I/O Virtualization; lets one physical NIC present multiple virtual functions directly to VMs.
- **TCP**: Transmission Control Protocol; connection-oriented transport used for the HTTP tests.
- **TPS**: Transactions Per Second; here the TCP connection rate for HTTP GET transactions.
- **UDP**: User Datagram Protocol; connectionless transport used for the throughput and latency tests.
- **VLAN**: Virtual LAN; Layer 2 traffic segmentation using 802.1Q tags.
- **vCPU**: Virtual CPU presented to a VM.
- **VM**: Virtual Machine.
- **VME**: HPE VM Essentials; the HPE virtualization offering that includes the HVM hypervisor, managed by Morpheus.
- **VR**: Virtual router; a routing instance with its own routing table.
- **vSRX**: HPE Juniper Networking virtual SRX firewall running Junos.

## Acknowledgments

Many thanks to Mark Barrett for his editorial work. This would not have been possible without Tomáš Louženský of HPE’s Czech office, who loaned the server. The Amsterdam POC team’s support was also invaluable, particularly that of Matthijs Nagel. Thanks also to Zacharias El Banna for providing valuable comments. Special thanks to David Roy for launching the new TechPost site and handling the publishing tasks, and to my manager, Kelly Brazil, for supporting the effort. Finally, kudos to the HPE Juniper Networking SRX engineering and product-line management teams for pushing the envelope.
