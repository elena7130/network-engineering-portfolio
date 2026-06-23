# Project 02 — OSPF Multi-Area Campus Network

## Project Overview

Build a campus network topology with multi-area OSPF, supporting scalable routing and hierarchical design for a university or business campus.

## Business Scenario

A growing campus network needs efficient routing, fast convergence, and segmented areas for different buildings, departments, and edge services.

## Network Topology

- Core routers forming the OSPF backbone (Area 0)
- Distribution routers in Area 1 and Area 2
- Layer 3 switches providing access routing and SVI interfaces
- Redundant links between distribution and core layers

## Technologies Used

- OSPF multi-area routing
- Layer 3 switching with SVIs
- Route summarization and area design
- Passive interfaces for edge ports
- Routing verification tools

## Configuration Highlights

- Configured OSPF area 0 on core devices
- Assigned distribution routers to non-backbone areas
- Established stable neighbor adjacencies and LSDB synchronization
- Used summary routes to reduce routing table size
- Applied passive-interface on access-facing ports

## Verification Results

- Verified adjacency state with `show ip ospf neighbor`
- Confirmed routes with `show ip route ospf`
- Tested end-to-end campus connectivity with traceroute
- Validated convergence after link changes

## Lessons Learned

- Keep area 0 central and avoid stub misconfiguration
- Use summarization where appropriate to reduce route churn
- Monitor OSPF neighbor status for fast problem isolation
- Document area assignments and interface costs clearly
