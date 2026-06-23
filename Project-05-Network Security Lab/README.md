# Project 05 — Network Security Lab

## Project Overview

Design a security-focused network lab that uses segmentation and access control to protect resources while allowing authorized services to flow.

## Business Scenario

An organization needs to enforce policy for user, guest, and server traffic while keeping critical services isolated from general access.

## Network Topology

- Internal LAN segments for users, servers, and guest access
- Firewall or router enforcing edge policies
- Segmented VLANs with controlled inter-VLAN access
- Internet access through NAT at the border

## Technologies Used

- VLAN segmentation and ACLs
- Network Address Translation (NAT)
- Port security and management access control
- DHCP filtering and secure network management
- Basic firewall and edge policy concepts

## Configuration Highlights

- Created secure VLANs for user, server, and guest traffic
- Implemented ACLs to restrict traffic between sensitive VLANs
- Configured NAT for internet access from internal networks
- Enabled port security and secure management access on devices

## Verification Results

- Tested ACL enforcement with allowed and denied traffic flows
- Confirmed NAT translations and internet access
- Verified segmented host connectivity without unauthorized cross-VLAN access
- Checked management access and device logging

## Lessons Learned

- Security is simpler when the network is segmented
- ACLs should be tested with both permit and deny cases
- NAT and access control need coordinated design
- Regular verification ensures policy remains effective
