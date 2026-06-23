# Project 01 — Enterprise Branch Network

## 1. Project Overview

This project simulates a small enterprise branch office network.

The goal is to design, configure, verify, and document a practical office network with multiple departments, centralized IP addressing, secure device management, internet access, and basic access control.

This project is designed for Junior Network Engineer, IT Support, NOC, and System Administrator entry-level roles.

---

## 2. Business Scenario

A small company operates from a single branch office with three departments:

* Human Resources
* Sales
* IT

The company requires network segmentation between departments, automatic IP address assignment, secure remote administration, and controlled access between internal networks.

The IT department must ensure that users can access required network services while limiting unnecessary access between departments.

The objective of this project is to implement a reliable and manageable branch office network using common enterprise networking technologies.

---

## 3. Business Requirements

The network must meet the following requirements:

* Separate HR, Sales, and IT departments using VLANs
* Provide DHCP service for end-user devices
* Enable communication between VLANs through inter-VLAN routing
* Allow internet access for internal users
* Secure network device management using SSH
* Restrict access to the IT management network
* Verify network connectivity and document the results

---

## 4. Network Topology

```text
                    Internet
                        |
                  R1 Edge Router
                        |
                  SW1 Core Switch
                   /     |     \
                  /      |      \
              VLAN 10  VLAN 20  VLAN 30
                HR      Sales     IT
```

---

## 5. IP Addressing Plan

| VLAN    | Department | Subnet          | Gateway      |
| ------- | ---------- | --------------- | ------------ |
| VLAN 10 | HR         | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | Sales      | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 | IT         | 192.168.30.0/24 | 192.168.30.1 |
| VLAN 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

---

## 6. Technologies Used

* VLAN
* 802.1Q Trunk
* Inter-VLAN Routing
* DHCP
* NAT
* ACL
* SSH
* RSTP
* Basic network troubleshooting

---

## 7. Implementation Summary

### VLAN Segmentation

Each department is assigned to a separate VLAN to reduce broadcast traffic and improve security.

### Inter-VLAN Routing

A Layer 3 device provides routing between VLANs so that departments can communicate when allowed.

### DHCP

DHCP is configured to automatically assign IP addresses to end-user devices.

### SSH Management

SSH is enabled for secure remote management of routers and switches.

### ACL Control

Access control lists are used to restrict unnecessary access to the IT management network.

---

## 8. Verification Results

| Test                                                    | Expected Result | Status  |
| ------------------------------------------------------- | --------------- | ------- |
| HR client receives DHCP address                         | Success         | Pending |
| Sales client receives DHCP address                      | Success         | Pending |
| IT client receives DHCP address                         | Success         | Pending |
| HR can ping default gateway                             | Success         | Pending |
| Sales can ping default gateway                          | Success         | Pending |
| Inter-VLAN routing works                                | Success         | Pending |
| Unauthorized access to IT management network is blocked | Success         | Pending |
| SSH login to network devices works                      | Success         | Pending |

---

## 9. Troubleshooting Notes

Troubleshooting steps are documented in `troubleshooting-notes.md`.

Common issues tested in this project include:

* Incorrect VLAN assignment
* Trunk misconfiguration
* DHCP pool errors
* Missing default gateway
* ACL blocking unexpected traffic
* SSH access failure

---

## 10. Business Value

This project demonstrates the ability to build and document a small enterprise network.

Business value includes:

* Improved department separation
* Better network manageability
* Reduced manual IP configuration
* Secure device administration
* Basic internal access control
* Clear troubleshooting documentation

---

## 11. Lessons Learned

* How to design VLANs based on business departments
* How to plan IP addressing for a small office
* How to verify DHCP and inter-VLAN routing
* How ACLs affect traffic flow
* How to document a technical project clearly for operational use
