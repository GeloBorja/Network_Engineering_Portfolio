# Network Infrastructure Design for a 40-Employee Sales Company on Cisco Packet Tracer
## Project Overview
ABC Sales Corporation is planning to establish a new small sales company with a total of 40 employees, distributed across 4 departments: Sales, Administrative, Information Technology (IT), and Human Resources (HR).
The company have no existing network infrastructure so the Network Engineer is required to build it from the ground up.

### Employee Distribution
The company's workforce is distributed across the following departments and positions:
- Sales Department: 25 Employees
- IT Department: 5 Employees
- Administrative Department: 4 Employees
- HR Department: 4 Employees
- Company Head: 1 Employee
- Receptionist: 1 Employee

### Technologies and Features
The network infrastructure was designed and implemented using Cisco Packet Tracer, incorporating the following technologies and features:
| Category | Technologies/Features | Purpose |
|---|---|---|
| Network Segmentation | VLANs, Inter-VLAN Routing | Virtually separates departments and enables communication between VLANs. |
| Network Redundancy | HSRP, ISP Dual Homing | Provides gateway and Internet connectivity redundancy. |
| Link Aggregation & Redundancy | EtherChannel(PAgP) | Combines multiple physical links to increase bandwidth and provide link redundancy. |
| WAN Connectivity & Authentication | PPPoE, CHAP | Supports ISP connectivity through PPPoE using CHAP for authentication | 
| Network Services | DHCP, FTP, NTP | Provides automatic IP addressing, file transfer, and time synchronization. |
| Network Security | ACLs, Port Security, DHCP Snooping, DAI | Protects against unauthorized device access, rogue DHCP servers, and ARP spoofing. |
| Loop Prevention | STP, Root Guard, Loop Guard | Prevents L2 loops and protects the spanning tree from unintended change. |
| STP Optimization & Protection | PortFast, BPDU Guard | Speed up edge-port connectivity and protection against unwanted BPDU activity. |
| Remote Management | SSH | Enables secure remote configurations. | 
| Network Address Translation | NAT | Translates private IP addresses to private for external network communication. |


### Office Layout and Facilities
The company is renting a facility that consists of 12 designated rooms and areas, which is organized as follows:
<p align="center">
  <img src="./office_layout.png" alt="Office Layout" width="1200">
</p>

