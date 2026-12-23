# Cisco Cornerstone Lab: Multi-Site Campus & WAN Architecture

*Design & Validation*

## Overview

This lab demonstrates a multi-site enterprise network built on Cisco IOS with a three-tier campus, redundant distribution and WAN edge paths, dynamic routing, encrypted branch connectivity, automated failover, and centralized network operations.

The focus is on how Layer 2 forwarding, first-hop redundancy, interior routing, WAN path selection, and monitoring operate together as one environment.

This lab is documented as a validated engineering case note, not a configuration walkthrough.

## Lab Objectives

- Build a three-tier access, distribution, and core architecture
- Separate user, guest, IT, server, and management traffic into dedicated VLANs
- Align spanning tree root placement with HSRP gateway ownership
- Implement Layer 2 and Layer 3 LACP port-channels
- Run OSPF Area 0 across the campus backbone
- Establish route-based IPsec connectivity to a remote branch
- Exchange summarized inter-site routes using eBGP, with filtered redistribution into OSPF
- Implement campus and WAN failover
- Validate failover for distribution uplink, ISP, and tunnel failures
- Centralize syslog collection and SNMPv3 monitoring
- Validate end-to-end campus-to-branch connectivity

---

## Topology

![Topology](topology.png)

---

## Campus Architecture

Dedicated VLANs separate user, guest, IT, server, and management traffic, with each access switch carrying only the VLANs required for its role.

Users (VLAN 10), Guest (VLAN 11) and Management (VLAN 99) use Cisco-Dist-SW1 as root bridge and active gateway; IT (VLAN 12) and Servers (VLAN 20) use Cisco-Dist-SW2. Each VLAN is a /24 within 10.10.0.0/16, with its gateway on .1 as the HSRP virtual address.

![VLAN Segmentation](vlan-segmentation.png)

HSRP gateway ownership is aligned with Rapid PVST+ root placement to maintain predictable forwarding across the distribution layer. The preferred active switch for each VLAN uses priority 110, while the standby uses priority 90. Preemption is enabled on both peers.

![Spanning Tree Root Placement](stp.png)

![HSRP](hsrp.png)

LACP provides Layer 2 aggregation between the distribution switches (Po3, forced 802.1Q trunk with DTP disabled) and Layer 3 aggregation toward the core (Po1 and Po2).

![EtherChannel](etherchannel.png)

All campus and branch Layer 2 trunks use a dedicated, unused native VLAN (999) with explicit allowed VLAN lists. VLANs 1 and 998 are excluded from these trunks. Unused access ports are administratively shut down and assigned to a dedicated parking VLAN (998). Neither VLAN 998 nor VLAN 999 has a Layer 3 gateway. At the branch, VLAN 999 terminates on an 802.1Q native subinterface with no IP address. VTP is disabled on all switches, with VLAN configurations managed locally.

![Trunk Hardening](trunk-hardening.png)

---

## Interior Routing

OSPF Area 0 provides campus routing, with preferred and backup distribution paths aligned to the STP and HSRP forwarding design.

Per-SVI OSPF cost tuning defines the preferred distribution path while preserving the peer as an alternate route. The standby switch's SVIs carry cost 50.

Transit links are /30s from 10.10.100.0/24 and run as OSPF point-to-point. Both WAN edges inject the default route and the branch summary 10.15.0.0/16 as external type 2 routes, metric 10 via Cisco-Edge-R1 and 50 via Cisco-Edge-R2. The core installs the branch route via Cisco-Edge-R1 and holds Cisco-Edge-R2's advertisement in the OSPF database as the alternate, independent of the internet default.

Loopbacks: Cisco-Dist-SW1 10.10.254.1, Cisco-Dist-SW2 10.10.254.2, Cisco-Core-SW1 10.10.254.10, Cisco-Edge-R1 10.10.254.20, Cisco-Edge-R2 10.10.254.21, Remote-Cisco-Edge-R1 10.15.254.20.

![OSPF](ospf.png)

---

## Campus Distribution Failover

IP SLA-based HSRP tracking and OSPF backup paths provide coordinated gateway and routing failover when the preferred distribution uplink becomes unreachable.

![Campus Distribution Failover](campus-failover.png)

The capture shows the tracked object timing out, the HSRP priority dropping from 110 to 80, below the standby peer at 90, gateway ownership moving to Cisco-Dist-SW2, and the core reinstalling the affected routes through the alternate path at cost 51.

The IT and server VLANs remain on Cisco-Dist-SW2 because their preferred gateway and routing paths already reside on that switch.

---

## WAN and Branch Connectivity

Dual route-based IPsec tunnels provide encrypted connectivity to the branch. Each site advertises a single summary over both tunnels: HQ 10.10.0.0/16, built only from campus /24s so an edge that loses the core withdraws it, and Branch 10.15.0.0/16. Redistribution in both directions is filtered with prefix-lists, and branch routes are tagged so they cannot re-enter BGP.

Cisco-Edge-R1's Tunnel1 (10.255.255.1) pairs with the branch's Tunnel1 (.2) as the primary path, and Cisco-Edge-R2's Tunnel1 (10.255.255.5) pairs with the branch's Tunnel2 (.6) as the backup. The branch prefers the primary through local preference 200 versus 100.

eBGP runs between AS 65001 (HQ) and AS 65002 (branch). IPsec uses IKEv1 with AES-256, SHA-1 and DH group 14 (legacy lab choices; see Scope and Limitations). NAT overload handles internet-bound traffic, with traffic between 10.10.0.0/16 and 10.15.0.0/16 exempt.

![VPN Tunnel](vpn-tunnel.png)

![BGP](bgp.png)

### ISP Failover

IP SLA tracks reachability of the ISP gateway. The tracked static default is advertised into OSPF, so when the probe fails, the core moves to Cisco-Edge-R2's default.

The failure was introduced upstream, with the WAN interface left up, so the probe rather than an interface state change triggers the failover.

![ISP Failover](isp-failover.png)

### Tunnel Failover

With ISP1 healthy, a Tunnel1 failure drops Cisco-Edge-R1's BGP session, Cisco-Edge-R1 withdraws 10.15.0.0/16 from OSPF, and the core moves branch traffic to Cisco-Edge-R2. Internet traffic stays on Cisco-Edge-R1: the branch route and the default route fail over independently.

In the tested scenario, Tunnel1 was administratively shut down at the branch, and the BGP session was torn down within seconds. A silent path failure relies on BGP hold timer expiration (see Scope and Limitations).

![Tunnel Failover](tunnel-failover.png)

End-to-end testing confirms successful campus-to-branch forwarding across the routed and encrypted path.

![End-to-End Connectivity](end-to-end-connectivity.png)

---

## Architecture Summary

### Campus

- Three-tier access, distribution, and core architecture
- Redundant distribution layer
- Dedicated functional VLANs
- Dual-homed access switches
- Rapid PVST+
- HSRP
- Layer 2 and Layer 3 LACP
- PortFast and BPDU Guard
- Dedicated unused native VLAN (999)
- Explicit trunk allowed VLAN lists
- Unused access ports disabled and isolated in VLAN 998
- VTP disabled on all switches
- Dedicated management network

### Routing

- OSPF Area 0 across the campus backbone
- Point-to-point OSPF transit links
- Full core adjacency with both distribution and WAN edge routers
- Per-SVI OSPF cost tuning for preferred and alternate distribution paths
- OSPF path preference aligned with STP and HSRP ownership
- Infrastructure loopbacks for stable routing identities
- Dynamically learned WAN default route
- Summarized eBGP route exchange
- Filtered mutual redistribution (prefix-lists and route tags)

### WAN

- Dual HQ edge routers
- Route-based IPsec
- Dual encrypted branch paths
- eBGP across both tunnels
- Branch path preference through local preference
- IP SLA and object tracking
- Primary and failover WAN routing
- NAT overload for internet-bound traffic
- Inter-site traffic excluded from internet NAT

### Operations

- Centralized Graylog syslog
- LibreNMS monitoring through SNMPv3
- Windows Server (AD DS, DNS, DHCP, NTP)
- SSHv2 only
- Syslog sourced from loopbacks (routed devices) and the management VLAN (switches)
- Centralized time synchronization

---

## Resiliency Behavior

- HSRP provides gateway failover between distribution switches
- OSPF maintains alternate Layer 3 paths through the peer distribution switch
- LACP preserves connectivity during individual member-link failure
- IP SLA-based HSRP tracking coordinates gateway ownership with distribution uplink reachability
- IP SLA and object tracking move the default path to the failover WAN edge when required
- Branch-route and default-route failover are controlled independently. In the tested tunnel failure, branch traffic moved to Cisco-Edge-R2 while internet traffic stayed on Cisco-Edge-R1; in the tested ISP gateway failure, only the default route moved. A complete ISP1 outage would also take down Tunnel1 and trigger both

---

## Operations and Monitoring

### Centralized Syslog

Graylog provides centralized visibility into infrastructure events, including interface changes, configuration activity, and tracking transitions.

![Graylog](graylog.png)

### SNMPv3 Monitoring

LibreNMS provides centralized device, interface, health, and routing protocol visibility across the campus and branch.

![LibreNMS](librenms.png)

---

## Key Takeaways

Resilient design comes down to answering one question at every layer: when this fails, what takes over, and does the network already know? Spanning tree, HSRP, and OSPF each answer that separately. A campus where those answers do not line up can still reach every destination, which is exactly what makes the misalignment hard to catch. Consistency here was deliberate, with each routed campus VLAN having one distribution switch that is its root bridge, its active gateway, and its preferred path to the core.

Sizing matters as much as the mechanism. A tracking decrement has to move the active HSRP priority below the standby peer, and a backup OSPF path has to remain valid while carrying a higher cost than the preferred path. Get either wrong and the feature is configured, running, and doing nothing. That kind of mistake can survive a configuration review.

Testing is the only thing that separates a recovery design from a recovery claim. Three failures were introduced on purpose: a distribution uplink, an ISP path, and a tunnel. Each moved to its alternate without manual intervention. Everything before those tests was reasoning about how the network should behave.

Logging and monitoring answer a question that live output cannot. A routing table shows what is installed now, not that a probe timed out, that a priority changed because of it, and that the routing path changed during the same failure event. Graylog preserves that sequence through event timestamps, and LibreNMS adds interface and health history at its polling interval, which allows a failure to be reconstructed rather than only witnessed.

All of it reduces to one thing: knowing where traffic goes before a failure and where it goes after. Redundancy alone leaves that unanswered. Defining, testing, and observing that transition is what makes the network operable by someone who did not build it.

---

## Scope and Limitations

- Single core switch; single branch router on one uplink
- Emulated internet: both ISP paths share one 192.168.4.0/24 segment
- IKEv1 and SHA-1, kept as legacy lab choices; production would use IKEv2 with SHA-256 or stronger
- Silent-failure detection relies on default BGP hold timers (no DPD or timer tuning)
- No TCP MSS clamping; TCP relies on path MTU discovery
- No HSRP track dampening
- Management plane not restricted by ACL
- Inter-VLAN security policy out of scope (covered in the Palo Alto labs)

---

## Lab Environment

- EVE-NG
- Cisco IOS routing and switching infrastructure
- Windows Server
  - Active Directory
  - DNS
  - DHCP
  - NTP
- Graylog
- LibreNMS
- Windows and Linux endpoints
