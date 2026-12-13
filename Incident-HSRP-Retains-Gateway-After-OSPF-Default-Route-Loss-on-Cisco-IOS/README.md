![Topology](topology.png)
![Fault Domain](fault-domain.png)
![Context](context.png)
![Failure](failure.png)
![Root Cause](root-cause.png)
![Validation](validation.png)

# Incident Case Study - HSRP Retains Active Gateway Ownership After OSPF Default Route Loss on Cisco IOS

## Overview

This case study reproduces an incident where a distribution switch retained active HSRP gateway ownership after losing its upstream default route, leaving users on a gateway that could not reach remote resources while a redundant path remained available. The failure occurred even though the routed uplink remained operational and IP SLA continued reporting the core switch as reachable.

The content is documented as a validated engineering case note rather than a configuration walkthrough.

## Impact

The headquarters workstation could reach its local virtual gateway but could no longer access the remote server across the site-to-site IPsec VPN. Automatic gateway failover did not occur, requiring manual intervention to restore connectivity.

## Symptoms Observed

- The affected OSPF adjacency stalled in EXSTART while the remaining core adjacencies were FULL
- The routed EtherChannel and its member interfaces remained operational
- The OSPF-learned default route was absent from the affected distribution switch
- IP SLA remained UP and HSRP retained active gateway ownership
- The local virtual gateway remained reachable while remote server connectivity failed

## Investigation Process

1. Reviewed EtherChannel and OSPF neighbor status and confirmed the routed uplink remained operational while the affected adjacency failed to reach FULL.
2. Examined the routing table and confirmed the OSPF-learned default route had been withdrawn.
3. Reviewed IP SLA and HSRP status and confirmed the directly connected core interface remained reachable and HSRP priority was unchanged.
4. Correlated Graylog syslog events with LibreNMS monitoring and identified repeated OSPF adjacency failures while the underlying interface remained operational.
5. Analyzed OSPF Database Description packets using Wireshark and identified mismatched Interface MTU values of 1400 and 1500 bytes.
6. Verified upstream routing and remote server connectivity through the alternate distribution switch.

## Root Cause

The core-side Port-channel IP MTU was reduced to 1400 bytes while the distribution-side IP MTU remained at 1500 bytes. The existing OSPF adjacency remained FULL until a controlled adjacency reset exposed the mismatch. During reestablishment, the core switch rejected Database Description packets advertising an Interface MTU greater than its local IP MTU, preventing database synchronization and resulting in withdrawal of the default route.

HSRP tracked only IP SLA reachability to the directly connected core interface, which remained reachable despite the withdrawal of the default route. As a result, automatic gateway failover did not occur.

## Resolution

The affected user VLAN HSRP priority was temporarily reduced to allow the healthy distribution switch to assume active gateway ownership and restore connectivity. The IP MTU override was removed from the core Port-channel, and the original HSRP priority was restored after upstream routing recovered.

Enhanced Object Tracking was implemented on both distribution switches, combining IP SLA reachability and default route availability using Boolean AND logic. Loss of either tracked condition reduces the preferred HSRP priority from 110 to 80, allowing the healthy peer at priority 90 to assume active gateway ownership.

## Validation After Fix

- All four core OSPF adjacencies returned to FULL and the affected distribution switch relearned its default route
- The original MTU failure was reproduced and default route withdrawal triggered an automatic HSRP priority reduction from 110 to 80 while IP SLA remained UP
- Ping and traceroute confirmed remote server connectivity through the alternate distribution path while the OSPF fault remained present
- Removal of the MTU mismatch triggered automatic HSRP failback and restored connectivity through the original forwarding path

## Engineering Lessons

- This pattern can occur during MTU standardization or network infrastructure changes when interface settings are modified without validating OSPF adjacency reestablishment.
- In redundant campus networks, operational uplinks and successful ICMP probes to directly connected neighbors do not confirm upstream routing availability. A distribution switch can retain active gateway ownership while lacking a usable route to remote resources.
- First-hop redundancy mechanisms should account for upstream routing dependencies in addition to direct neighbor reachability. Combining IP SLA and route tracking can address this failure condition, although default route availability alone does not guarantee end-to-end connectivity.

## Lab Environment

- Cisco IOS routers and Layer 3 switches
- Graylog
- LibreNMS
- Wireshark
- Servers
- Client workstations
- EVE-NG lab environment

## Status

Validated and complete.
