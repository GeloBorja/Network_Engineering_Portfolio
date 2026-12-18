# Network Infrastructure Design for a Small Sales Company on Cisco Packet Tracer
## Project Overview
ABC Sales Corporation is planning to establish a new small sales company with a total of 31 employees, distributed across 4 departments: Sales, Administrative, Information Technology (IT), and Human Resources (HR).
The company have no existing network infrastructure so the Network Engineer is required to build it from the ground up.

### Employee Distribution
The company's workforce is distributed across the following departments and positions:
- Sales Department: 16 Employees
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
| WAN Connectivity & Authentication | PPPoE, CHAP | Supports ISP connectivity through PPPoE using CHAP for authentication. | 
| Network Services | DHCP, DNS, FTP, NTP | Provides automatic IP addressing, domain name resolution, file transfer, and time synchronization. |
| Network Security | ACLs, Port Security, DHCP Snooping, DAI | Protects against unauthorized device access, rogue DHCP servers, and ARP spoofing. |
| Loop Prevention | STP, Root Guard, Loop Guard | Prevents L2 loops and protects the spanning tree from unintended change. |
| STP Optimization & Protection | PortFast, BPDU Guard | Speed up edge-port connectivity and protection against unwanted BPDU activity. |
| Remote Management | SSH | Enables secure remote configurations. | 
| Network Address Translation | NAT | Translates private IP addresses to public for external network communication. |


### Office Layout and Facilities
The company is renting a facility that consists of 12 designated rooms and areas, which is organized as follows:
<p align="center">
  <img src="./Office_Layout.png" alt="Office Layout" width="1200">
</p>

### Subnetting Scheme
| VLAN ID | Subnet Name | Network | Usable Host Range | Gateway |
|---|---|---|---|---|
| 10 | EMPLOYEE_WIFI | 192.168.1.0/26 | .1 - .62 | 192.168.1.1 |
| 20 | GUEST_WIFI | 192.168.1.64/26 | .65 - .126 | 192.168.1.65 |
| 30 | VOICE | 192.168.1.128/27 | .129 - .190 | 192.168.1.129 |
| 40 | SALES | 192.168.1.192/27 | .193 - .222 | 192.168.1.193 |
| 50 | IT | 192.168.1.224/28 | .225 - .238 | 192.168.1.225 |
| 60 | ADMIN | 192.168.1.240/28 | .241 - .254 | 192.168.1.241 |
| 70 | MANAGEMENT | 192.168.2.0/28 | .1 - .14 | 192.168.2.1 |
| 80 | SERVERS | 192.168.2.16/29 | .17 - .22 | 192.168.2.17 |
| 90 | HR | 192.168.2.24/29 | .25 - .30 | 192.168.2.25 |
| 100 | RECEPTION | 192.168.2.32/29 | .33 - .38 | 192.168.2.33 |
| 110 | CONFERENCE | 192.168.2.40/29 | .41 - .46 | 192.168.2.41 |
| 120 | EXECUTIVE | 192.168.2.48/29 | .49 - .54 | 192.168.2.49 |


### Network Topology
<p align="center">
  <img src="./Enterprise_Network_Topology.png" alt="Network Topology" width="1200">
</p>

## Port Assignment Scheme

### SRV_ASW_01 
| Local Port | Connected Device | Remote Port | VLAN | Purpose |
|---|---|---|---|---|
| G0/1 | SRV-DSW-01 | G1/0/5 | TRUNK | EtherChannel Gateway for VLAN 10, 20, 30, 40, 60, 70 |
| G0/2 | SRV-DSW-01 | G1/0/6 | TRUNK | EtherChannel Gateway for VLAN 10, 20, 30, 40, 60, 70 |
| FA0/1 - FA0/16 | SALES PCs & IP Phones 01 - 15 | FA0/0, SWITCH | DATA - 40, VOICE - 30 | Access ports for the SALES PCs & IPPs |
| FA0/17 | IT_PRN_01 | FA0/0 | 30 | Access port for the IT printer. |
| FA0/18 - FA0/21 | ADMINISTRATIVE PCs & IP Phones 01 - 04 | FA0/0, SWITCH | DATA - 60, VOICE - 30 | Access ports for the ADMIN PCs & IPPs |
| FA0/22 | AD-PRN-01 | FA0/0 | 60 | Access port for the ADMIN printer. |
| FA0/23 | HA-AP-01 | PORT 0 | 10 | Access port for the GUEST-WIFI Hallway AP. |
| FA0/24 | HA-AP-02 | PORT 0 | 20 | Access port for the EMPLOYEE-WIFI Hallway AP. |

### SRV_ASW_02
| Local Port | Connected Device | Remote Port | VLAN | Purpose |
|---|---|---|---|---|


