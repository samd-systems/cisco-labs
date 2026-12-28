![Topology](topology.png)
![Fault Domain](fault-domain.png)
![Healthy DHCP Relay](relay-baseline.png)
![DHCP Address Assignment Failure](failure.png)
![Static Test Connectivity](connectivity.png)
![DHCP Snooping Statistics](snooping-statistics.png)
![DHCP Relay Configuration](relay-configuration.png)
![DHCP Relay Rejection](root-cause.png)
![DHCP Relay Trust Configuration](resolution.png)
![DHCP Recovery](recovery.png)
![DHCP Snooping Validation](validation.png)

# Incident Case Study - Hidden DHCP Failure at Distribution Relays on Cisco IOS

## Overview

This case study reproduces an incident where clients in the headquarters user VLAN, VLAN 10, stopped receiving IPv4 addresses from the centralized DHCP service. The disruption was limited to dynamic address assignment, while forwarding and routed connectivity remained available.

The content is documented as a validated engineering case note rather than a configuration walkthrough.

## Impact

Any VLAN 10 client that needed a new lease, such as a newly connected device or one whose lease had expired, was left without an address. Affected users lost access to domain services, internal applications, shared resources, the internet and remote sites. The number of affected users could grow over time as more devices request new leases.

## Symptoms Observed

- User-02, the affected workstation, was left without an IPv4 address in VLAN 10
- Windows reported that it was unable to contact the DHCP server
- Its address request timed out without receiving a DHCP Offer

## Investigation Process

1. Compared the failed exchange against a known-good capture taken at the Windows DHCP server. In that exchange, both distribution switches relayed requests to 10.10.20.10, each populating the gateway IP address field (giaddr) with its own VLAN 10 SVI address.

2. Isolated the problem to DHCP by assigning a temporary static address (10.10.10.10) to a test workstation on Access-SW1. The test workstation reached the VLAN 10 gateway (10.10.10.1) and the DHCP server (10.10.20.10) with 0% packet loss.

3. Examined DHCP snooping on the access switch serving the affected users, Access-SW1. The feature was operational for VLAN 10 with Option 82 insertion enabled. Both distribution-facing uplinks were trusted, and client-facing interfaces were untrusted. The forwarded packet counter increased from 101 to 105 while the dropped packet counters stayed at zero, and no bindings had been learned. Together, the rising count and the lack of drops pointed to a failure beyond the access layer.

4. Examined the distribution-layer DHCP relay configuration. Dist-SW1 and Dist-SW2 retained their helper address of 10.10.20.10 on the VLAN 10 SVIs. The relay information trusted-sources table on Dist-SW1 contained no entries. Since the known-good capture showed each switch relaying VLAN 10 requests, either relay agent could have been the point of failure.

5. Enabled targeted DHCP packet debugging on Dist-SW1 while User-02 retried its request. To minimize processing overhead, debugging was limited to DHCP packets and disabled immediately after the relevant output was captured. The output reported inconsistent relay information, with Option 82 present while giaddr was zero. The rejected packets matched the Option 82 insertion configured on Access-SW1.

## Root Cause

DHCP snooping on Access-SW1 inserted Option 82, containing the circuit ID and remote ID, into client broadcasts without populating giaddr, as expected for a Layer 2 switch.

Cisco IOS relay agents treat a packet carrying Option 82 with a zero giaddr as inconsistent unless the receiving interface is trusted. Neither distribution switch had been configured to trust Option 82 inserted at the access layer, so both relay agents rejected the requests, leaving VLAN 10 without a functioning DHCP relay path.

## Resolution

The `ip dhcp relay information trusted` command was configured on the VLAN 10 SVI of both distribution switches. This allowed the relay agents to accept DHCP requests containing Option 82 with a zero giaddr.

Trust was limited to those SVIs rather than applied globally, and the access-layer snooping configuration, including Option 82 insertion, was left in place. No helper address, HSRP or routing changes were needed.

## Validation After Fix

- User-02 acquired IPv4 address 10.10.10.100/24 with the correct default gateway and DNS suffix
- Ping tests to the default gateway and centralized DHCP server returned 0% packet loss
- Access-SW1 learned a dynamic snooping binding for 10.10.10.100 on GigabitEthernet0/3 in VLAN 10
- The snooping counters showed 178 forwarded packets and zero dropped packets
- Snooping protections, including Option 82 insertion and hardware address and giaddr verification, remained enabled
- Both distribution-facing uplinks remained trusted and client-facing interfaces remained untrusted

## Engineering Lessons

- This pattern can occur during security hardening, campus expansion or equipment migration when downstream switches insert Option 82 and upstream DHCP relay agents are not configured to accept it, particularly when access and distribution changes are planned separately
- Lease acquisition failures can initially affect new or reconnecting clients while devices with valid leases continue operating, making the impact less immediately apparent
- A workstation with a temporary static address helps separate DHCP failure from general connectivity problems, but successful ICMP tests prove only IP reachability. Validation after a security change should include a fresh lease acquisition and a snooping binding check
- Snooping counters, binding tables and targeted relay debugging together locate where DHCP packets are rejected, including conditions that routine logs do not show
- Relay information trust should be scoped to the interfaces that receive Option 82 from the access layer, keeping client-facing snooping protections in place

## Lab Environment

- Cisco IOS Layer 2 and Layer 3 switches
- Windows Server DHCP
- Windows client workstations
- EVE-NG lab environment

## Status

Validated and complete.
