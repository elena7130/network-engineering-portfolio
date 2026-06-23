# Project 03 — Network Troubleshooting Cases

## Project Overview

Capture common network faults and repair workflows for real-world issues such as VLAN misconfigurations, STP loops, OSPF neighbor failures, and DHCP outages.

## Business Scenario

A network operations team must diagnose and remediate service-impacting issues quickly to minimize downtime and restore normal business operations.

## Network Topology

- Mixed environment with access switches, distribution routers, and end devices
- Multiple VLANs and trunk links
- Routed OSPF segments and DHCP-serving devices
- Problematic links or misconfigured devices injected for troubleshooting practice

## Technologies Used

- Spanning Tree Protocol (STP/RSTP)
- VLAN and trunk verification
- OSPF routing and neighbor diagnostics
- DHCP service and lease validation
- Logging and command-based troubleshooting

## Configuration Highlights

- Identified and fixed incorrect VLAN tagging and trunk native VLAN mismatches
- Resolved STP topology issues by correcting root bridge configuration and port roles
- Repaired OSPF network statement and area misconfigurations
- Restored DHCP scope bindings and relay settings

## Verification Results

- Used `show spanning-tree`, `show vlan`, and `show interfaces trunk`
- Confirmed OSPF neighbors and route advertisement
- Verified DHCP lease assignment and client connectivity
- Validated restored end-to-end reachability for impacted hosts

## Lessons Learned

- Start troubleshooting with a clear topology map
- Verify physical connectivity before assuming logical failures
- Isolation and step-by-step checks prevent wasted effort
- Keep configuration backups for faster rollback
