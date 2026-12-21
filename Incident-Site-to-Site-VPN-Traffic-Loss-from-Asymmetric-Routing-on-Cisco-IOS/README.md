![Topology](topology.png)
![Fault Domain](fault-domain.png)
![Connectivity Failure](failure.png)
![Redistribution Policy Error](root-cause.png)
![Incorrect OSPF and CEF Route Selection](routing-failure.png)
![IPsec Decryption and uRPF Drops](urpf-drops.png)
![Asymmetric IPsec Traffic](packet-capture.png)
![Validation](validation.png)

# Incident Case Study - Site-to-Site VPN Traffic Loss from Asymmetric Routing on Cisco IOS

## Overview

This case study reproduces an incident scenario where inter-site connectivity failed despite both site-to-site IPsec tunnels remaining operational, all core OSPF adjacencies remaining FULL and both branch BGP sessions remaining established. Traffic between headquarters and the remote branch was routed asymmetrically, causing strict Unicast Reverse Path Forwarding (uRPF) at the branch to reject incoming traffic.

Strict uRPF was enabled on both branch tunnel interfaces for this case study.

The content is documented as a validated engineering case note rather than a configuration walkthrough.

## Impact

The headquarters workstation and remote branch server could no longer communicate across the site-to-site IPsec VPN. Ping tests initiated from both locations returned 100% packet loss despite both VPN sessions remaining operational.

## Symptoms Observed

- Both IPsec tunnel interfaces remained up/up and both IPsec sessions reported UP-ACTIVE
- All four core OSPF adjacencies remained FULL and both branch BGP sessions remained established
- The core switch selected Edge-R2 while the branch continued to prefer Tunnel1 through Edge-R1
- IPsec counters showed successfully decrypted and verified packets on Tunnel2 without send or receive errors
- Strict uRPF verification drops increased on Tunnel2
- Inter-site connectivity failed in both directions

## Investigation Process

1. Reviewed OSPF neighbor status, BGP session status and IPsec session status during the incident and confirmed that the control plane and VPN sessions remained operational.
2. Examined the OSPF external LSAs, core routing table and CEF entries. Edge-R1 advertised the branch summary (10.15.0.0/16) as E2 with metric 10, while Edge-R2 advertised it as E1 with metric 50. The core selected Edge-R2 with a total metric of 51 and next hop 10.10.100.14 through GigabitEthernet1/1.
3. Reviewed branch BGP path selection and confirmed that the HQ summary (10.10.0.0/16) remained preferred through Tunnel1 due to a local preference of 200 compared with 100 through Tunnel2.
4. Examined IPsec and uRPF interface counters on the branch router. Tunnel2 showed 4,367 successfully decrypted and verified packets with zero IPsec send or receive errors. Its cumulative uRPF verification drop counter reached 2,582 during the failure test, while the CEF return path toward HQ remained through Tunnel1.
5. Analyzed ESP traffic captured on the branch WAN interface during an earlier reproduction and observed outbound traffic toward Edge-R1 and inbound traffic from Edge-R2, consistent with the asymmetric forwarding identified in CEF. The encrypted capture did not expose the inner ICMP packets.
6. Reviewed the BGP-to-OSPF redistribution policy on Edge-R2 and identified that the branch summary was being advertised as E1 instead of E2.

## Root Cause

The BGP-to-OSPF redistribution policy on Edge-R2 was changed from external metric type 2 to type 1 while retaining an external metric of 50. OSPF preferred the resulting E1 route over the E2 route advertised by Edge-R1 with an external metric of 10, redirecting HQ-to-branch traffic through Tunnel2.

The branch continued to prefer Tunnel1 toward HQ based on BGP local preference. Strict uRPF rejected incoming HQ traffic on Tunnel2 because the CEF return path to the source pointed through Tunnel1 rather than the receiving interface. The same condition prevented replies from reaching the branch for traffic initiated from the branch.

## Resolution

The BGP-to-OSPF redistribution policy on Edge-R2 was restored to external metric type 2. The original OSPF metrics and BGP local preference values were retained, restoring primary WAN path selection in both directions.

Strict uRPF remained enabled on both branch tunnel interfaces throughout remediation. No changes to BGP or IPsec configuration were required.

## Validation After Fix

- Both edge routers advertised the branch summary as E2 again, with metrics of 10 and 50 respectively
- The core reinstalled the E2 route with metric 10 through Edge-R1, with CEF selecting 10.10.100.10 via GigabitEthernet1/0
- Ping and traceroute tests confirmed 0% packet loss and forwarding through the primary WAN path in both directions
- Strict uRPF remained enabled on both branch tunnels. CLI counter readings taken before and after post-recovery connectivity testing remained unchanged at 0 drops on Tunnel1 and 2,699 drops on Tunnel2

IPsec and uRPF counters are cumulative, include background traffic, and do not correspond to individual ping attempts. WAN failover with strict uRPF enabled was not evaluated as part of this incident.

## Engineering Lessons

- This pattern can occur during redistribution policy changes when external metric types are modified without validating route selection on both sides of a redundant WAN.
- OSPF external route type takes precedence over the numerical metric when comparing E1 and E2 routes for the same destination. BGP local preference influences path selection independently at the remote site.
- Operational tunnel interfaces, established routing adjacencies and successful IPsec decryption do not guarantee end-to-end forwarding. Source validation can reject legitimate traffic after decryption.
- Strict uRPF on redundant WAN paths requires careful validation of reverse-path routing. Where asymmetric forwarding is expected, loose or feasible-path source validation may be more appropriate, depending on platform support and security requirements.
- In this incident, tunnel status and routing adjacency monitoring alone would not have detected the forwarding failure. Monitoring uRPF verification drop counters where supported, combined with end-to-end connectivity monitoring, can help identify this condition before users report it.

## Lab Environment

- Cisco IOS routers and Layer 3 switches
- Dual route-based IPsec VPNs
- Wireshark
- Servers
- Client workstations
- EVE-NG lab environment

## Status

Validated and complete.
