![Topology](topology.png)
![Fault Domain](fault-domain.png)
![Connectivity Failure](failure.png)
![Single Uplink Mismatch Contained by Redundancy](redundancy.png)
![Trunk Configuration and Forwarding Failure](root-cause.png)
![Spanning Tree PVID Inconsistencies](stp-inconsistency.png)
![Graylog Spanning Tree Events](graylog.png)
![Syslog Delivery Failure](syslog-failure.png)
![STP Recovery](validation.png)

# Incident Case Study - VLAN Forwarding Failure Across Redundant Campus Uplinks on Cisco IOS

## Overview

This case study reproduces an incident where an access switch lost management connectivity despite both redundant campus uplinks and its management SVI remaining up/up. User VLAN forwarding continued, while Rapid PVST+ blocked the affected VLANs on both uplinks after detecting native VLAN inconsistencies.

The content is documented as a validated engineering case note rather than a configuration walkthrough.

## Impact

The headquarters workstation (10.10.10.10) could no longer reach the management interface of Access-SW1 (10.10.99.31), and centralized syslog delivery from the switch was disrupted. User connectivity through the VLAN 10 gateway (10.10.10.1) was unaffected, and the impact was limited to the affected access switch.

## Symptoms Observed

- Both physical uplinks remained up/up and continued operating as 802.1Q trunks
- The VLAN 99 management SVI remained up/up despite loss of management reachability
- VLANs 99 and 999 remained allowed and active on both trunks but were no longer forwarding
- Rapid PVST+ reported four PVID inconsistencies across two physical uplinks
- Access-SW1 identified itself as the root bridge for its isolated VLAN 99 spanning-tree instance
- VLAN 10 continued forwarding through the primary uplink
- Graylog received PVID inconsistency events from the distribution switches, but corresponding events from Access-SW1 were absent after its second uplink was affected

## Investigation Process

1. Confirmed the scope of the impact from the headquarters workstation. Ping tests to the Access-SW1 management interface (10.10.99.31) failed, while tests to the VLAN 10 gateway (10.10.10.1) succeeded.

2. Verified interface and trunk status on Access-SW1. Both uplinks and the VLAN 99 management SVI remained up/up, and both trunks still allowed VLANs 10, 99 and 999. However, only VLAN 10 remained in the spanning-tree forwarding state, and VLANs 99 and 999 were not forwarding on either uplink.

3. Examined the spanning-tree state. Rapid PVST+ reported four PVID inconsistencies covering VLANs 99 and 999 on both uplinks. Access-SW1 had elected itself root for its isolated VLAN 99 instance, while VLAN 10 retained its original root forwarding and alternate blocking roles.

4. Correlated Graylog events from Access-SW1 (10.10.99.31), Dist-SW1 (10.10.99.2) and Dist-SW2 (10.10.99.3). PVID errors were first reported by Access-SW1 and Dist-SW1 for the Gi0/1 uplink, and later by Dist-SW2 for the Gi0/2 uplink. No corresponding Access-SW1 event was received for the second uplink. The messages identified the receiving and originating VLAN IDs on each affected interface.

5. Reconstructed the failure sequence. While only Gi0/1 was inconsistent, Gi0/2 had taken over as the VLAN 99 root port, with the root path cost increasing from 4 to 7 through Dist-SW2 and Port-channel3, and management connectivity remained available. Service was lost only after the second uplink became inconsistent.

6. Tested centralized syslog delivery independently from local message generation. Five identifiable test messages were generated locally on Access-SW1. A Graylog search for the identical message text and source IP returned zero results, confirming the loss of in-band syslog visibility while local logging remained functional.

7. Compared the trunk configuration at both ends of each uplink and identified that both Access-SW1 uplinks used native VLAN 99, while Dist-SW1 GigabitEthernet0/0 and Dist-SW2 GigabitEthernet1/2 retained native VLAN 999.

## Root Cause

The native VLAN on both Access-SW1 uplinks was changed from VLAN 999 to VLAN 99, while the corresponding distribution trunks retained native VLAN 999.

A native VLAN mismatch causes untagged traffic to be classified into different VLANs at each end of a trunk. Rapid PVST+ detected that the originating VLAN identified in a received BPDU did not match the receiving VLAN, resulting in a Port VLAN ID (PVID) inconsistency. STP blocked both the local and peer VLANs (99 and 999) on the affected links to protect against inconsistent Layer 2 forwarding and potential loops.

The initial mismatch was contained by the redundant uplink. Applying the same error to both paths created a common-mode configuration failure, leaving the management VLAN without a usable path to the distribution layer. VLAN 10 remained correctly tagged and maintained its existing spanning-tree forwarding path.

The loss of syslog delivery was a consequence of management isolation, not a failure of the switch's logging function.

## Resolution

The native VLAN configuration on Access-SW1 was restored to VLAN 999 in two stages.

First, GigabitEthernet0/2 was corrected while GigabitEthernet0/1 remained misconfigured. Rapid PVST+ automatically cleared the PVID inconsistencies for VLANs 99 and 999 on the restored uplink, reducing the inconsistency count from four to two. Management connectivity recovered, demonstrating that restoring one valid uplink was sufficient to restore service.

GigabitEthernet0/1 was then corrected, restoring consistent native VLAN configuration across both redundant trunks. No interface restart, spanning-tree protection bypass or routing changes were required.

## Validation After Fix

- Both Access-SW1 uplinks were restored to native VLAN 999
- The STP inconsistency table returned zero entries
- Access-SW1 again recognized Dist-SW1 as the VLAN 99 root bridge
- Gi0/1 returned to root forwarding and Gi0/2 returned to alternate blocking, with a root path cost of 4
- Management and VLAN 10 gateway ping tests were successful after remediation
- A new recovery syslog test message was successfully received by Graylog from Access-SW1, confirming restored centralized log delivery

Cisco IOS log timestamps are shown in UTC and Graylog timestamps in Pacific Standard Time.

## Engineering Lessons

- This pattern can occur during access switch replacement or trunk standardization, when a staged configuration is applied to redundant uplinks without validating the native VLAN at both ends of each trunk
- Physical redundancy is not sufficient protection against a common-mode configuration error. Both redundant paths must be validated independently after staging or modifying campus uplinks
- An operational trunk and an up/up SVI do not guarantee Layer 2 forwarding. VLAN-specific STP state must be verified alongside interface status and allowed VLAN configuration
- Rapid PVST+ can protect VLAN separation by blocking inconsistent paths without disrupting unrelated VLANs on the same physical trunk. The protection mechanism operated as intended, and the underlying configuration mismatch caused the outage
- In-band management and centralized syslog depend on a usable management forwarding path. When an isolated device stops reporting, logs from its adjacent switches become an important source of diagnostic evidence
- Independent out-of-band management, where available, can preserve administrative and diagnostic access when in-band management connectivity fails
- Standardizing an unused native VLAN, restricting allowed VLANs and validating both ends of every trunk reduce the risk of inconsistent VLAN classification

## Lab Environment

- Cisco IOS Layer 2 and Layer 3 switches
- Graylog
- Client workstation
- EVE-NG lab environment

## Status

Validated and complete.
