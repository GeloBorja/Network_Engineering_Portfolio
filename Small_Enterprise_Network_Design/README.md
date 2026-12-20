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
| Remote Management | SSH | Enables secure remote configuration. | 
| Network Address Translation | NAT | Translates private IP addresses to public for external network communication. |


### Office Layout and Facilities
The company is renting a facility that consists of 12 designated rooms and areas, which is organized as follows:
<p align="center">
  <img src="./Office_Layout.png" alt="Office Layout" width="1200">
</p>

### Subnetting Scheme
| VLAN ID | Subnet Name | Network | Usable Host Range | Gateway |
|---|---|---|---|---|
| 10 | EMPLOYEE_WIFI | 192.168.1.0/26 | 192.168.1.1 - 192.168.1.62 | 192.168.1.1 |
| 20 | GUEST_WIFI | 192.168.1.64/26 | 192.168.1.65 - 192.168.1.126 | 192.168.1.65 |
| 30 | VOICE | 192.168.1.128/26 | 192.168.1.129 - 192.168.1.190 | 192.168.1.129 |
| 40 | SALES | 192.168.1.192/27 | 192.168.1.193 - 192.168.1.222 | 192.168.1.193 |
| 50 | IT | 192.168.1.224/28 | 192.168.1.225 - 192.168.1.238 | 192.168.1.225 |
| 60 | ADMIN | 192.168.1.240/28 | 192.168.1.241 - 192.168.1.254 | 192.168.1.241 |
| 70 | MANAGEMENT | 192.168.2.0/28 | 192.168.2.1 - 192.168.2.14 | 192.168.2.1 |
| 80 | SERVERS | 192.168.2.16/29 | 192.168.2.17 - 192.168.2.22 | 192.168.2.17 |
| 90 | HR | 192.168.2.24/29 | 192.168.2.25 - 192.168.2.30 | 192.168.2.25 |
| 100 | RECEPTION | 192.168.2.32/29 | 192.168.2.33 - 192.168.2.38 | 192.168.2.33 |
| 110 | CONFERENCE | 192.168.2.40/29 | 192.168.2.41 - 192.168.2.46 | 192.168.2.41 |
| 120 | EXECUTIVE | 192.168.2.48/29 | 192.168.2.49 - 192.168.2.54 | 192.168.2.49 |
| 130 | TRANSPORT | 


### Network Topology
<p align="center">
  <img src="./Enterprise_Network_Topology.png" alt="Network Topology" width="1200">
</p>

## Port Assignment Scheme

### SRV_ASW_01 (Server Room - Access Switch 1)
| Local Port | Connected Device | Remote Port | VLAN | Purpose |
|---|---|---|---|---|
| G0/1 | SRV_DSW_01 | G1/0/5 | TRUNK (Allowed: 10, 20, 30, 40, 50, 70) | Link 1 of EtherChannel Group 1, a Gateway for VLAN  10, 20, 30, 40, 50, 70. |
| G0/2 | SRV_DSW_01 | G1/0/6 | TRUNK (Allowed: 10, 20, 30, 40, 50, 70) | Link 2 EtherChannel Group 1, a Gateway for VLAN  10, 20, 30, 40, 50, 70. |
| F0/1 - F0/16 | SALES PCs & IP Phones (01 - 16) | F0/0, SWITCH | DATA = 40, VOICE = 30 | Access ports for the SALES PCs & IPPs. |
| F0/17 | SA_PRN_01 | F0/0 | 30 | Access port for the SALES printer. |
| F0/18 - F0/21 | ADMINISTRATIVE PCs & IP Phones (01 - 04) | FA0/0, SWITCH | DATA = 60, VOICE = 30 | Access ports for the ADMIN PCs & IPPs. |
| F0/22 | AD_PRN_01 | F0/0 | 60 | Access port for the ADMIN printer. |
| F0/23 | HA_AP_01 | PORT 0 | 10 | Access port for the GUEST_WIFI Hallway AP. |
| F0/24 | HA_AP_02 | PORT 0 | 20 | Access port for the EMPLOYEE_WIFI Hallway AP. |

### SRV_ASW_02 (Server Room - Access Switch 2)
| Local Port | Connected Device | Remote Port | VLAN | Purpose |
|---|---|---|---|---|
| G0/1 | SRV_DSW_02 | G1/0/7 | TRUNK (Allowed: 10, 20, 30, 50, 70, 80, 90, 100, 110) | Link 1 of EtherChannel Group 2, a Gateway for VLAN 10, 20, 30, 50, 70, 80, 90, 100, 110. |
| G0/2 | SRV_DSW_02 | G1/0/8 | TRUNK (Allowed: 10, 20, 30, 50, 70, 80, 90, 100, 110) | Link 2 of EtherChannel Group 2, a Gateway for VLAN 10, 20, 30, 50, 70, 80, 90, 100, 110. |
| F0/1 - F0/5 | IT PCs & IP Phones (01 - 06) | F0/0, SWITCH | DATA =  50, VOICE = 30 | Access ports for the IT PCs & IPPs. |
| F0/6 | IT_PRN_01 | F0/0 | 50 | Access port for the IT printer. |
| F0/7 - F0/11 | HR PCs & IP Phones (01 - 04) | F0/0, SWITCH | 90 | Access ports for the HR PCs & IPPs. |
| F0/12 | HR_PRN_01 | F0/0 | 90 | Access port for the HR printer. |
| F0/13 | SRV_DHCP/DNS/NTP_01 | F0/0 | 80 | Access port for the DHCP/DNS/NTP server. |
| F0/14 | SRV_FILE_01 | F0/0 | 80 | Access port for the File server. |
| F0/15 | REC_PC_01 & REC_IPP_01 | F0/0 | 100 | Access port for the Receptionist PC & IPP. |
| F0/16 | REC_STV_01 | F0/0 | 100 | Access ports for the Reception Area Smart TV 1. |
| F0/16 | REC_STV_02 | F0/0 | 100 | Access ports for the Reception Area Smart TV 2. |
| F0/17 | REC_AP_01 | PORT 0 | 10 | Access port for the GUEST_WIFI Reception Area AP. |
| F0/18 | REC_AP_02 | PORT 0 | 20 | Access port for the EMPLOYEE_WIFI Reception Area AP. |
| F0/19 | CONF_PC_01 | F0/0 | 110 | Access port for the Conference Room PC. |
| F0/20 | CONF_STV_01 | F0/0 | 110 | Access port for the Conference Room Smart TV. |
| F0/21 | EXEC_PC_01 & EXEC_IPP_01 | F0/0 | 120 | Access port for the Company Head PC and IPP. |
| F0/22 | SA/AD_AP_01 | PORT 0 | 10 | Access port for the GUEST_WIFI Sales and Admin Area AP. | 
| F0/22 | SA/AD_AP_02 | PORT 0 | 20 | Access port for the EMPLOYEE_WIFI Sales and Admin Area AP. | 

### SRV_DSW_01 (Server Room - Distribution Switch 1)
| Local Port | Connected Device | Remote Port | IPv4 Address |VLAN | Purpose |
|---|---|---|---|---|---|
| G1/0/1 | SRV_RTR_01 | G0/1 | NOT YET | NOT A SWITCHPORT | Link 1 of EtherChannel Group 3 to Router 1. |
| G1/0/2 | SRV_RTR_01 | G0/2 | NOT YET | NOT A SWITCHPORT | Link 2 of EtherChannel Group 3 to Router 1. |
| G1/0/3 | SRV_RTR_02 | G0/1 | NOT YET | NOT A SWITCHPORT | Link 1 of EtherChannel Group 4 to Router 2. | 
| G1/0/4 | SRV_RTR_02 | G0/2 | NOT YET | NOT A SWITCHPORT | Link 2 of EtherChannel Group 4 to Router 2. | 
| G1/0/5 | SRV_ASW_01 | G0/1 | NOT YET | TRUNK (Allowed: 10, 20, 30, 40, 50, 70) | Link 1 of EtherChannel Group 1 to Access Switch 1. |
| G1/0/6 | SRV_ASW_01 | G0/2 | NOT YET | TRUNK (Allowed: 10, 20, 30, 40, 50, 70) | Link 2 of EtherChannel Group 1 to Access Switch 1. |
| G1/0/7 | SRV_ASW_02 | G0/1 | NOT YET | TRUNK (Allowed: 10, 20, 30, 50, 70, 80, 90, 100, 110) | Link 1 of EtherChannel Group 2 to Access Switch 2. |
| G1/0/8 | SRV_ASW_02 | G0/2 | NOT YET | TRUNK (Allowed: 10, 20, 30, 50, 70, 80, 90, 100, 110) | Link 2 of EtherChannel Group 2 to Access Switch 2.  |
| SVI Vlan10 | None | None | NOT YET | 10 | Virtual Gateway for VLAN 10. |
| SVI Vlan20 | None | None | NOT YET | 20 | Virtual Gateway for VLAN 20. |
| SVI Vlan30 | None | None | NOT YET | 30 | Virtual Gateway for VLAN 30. |
| SVI Vlan40 | None | None | NOT YET | 40 | Virtual Gateway for VLAN 40. |
| SVI Vlan50 | None | None | NOT YET | 50 | Virtual Gateway for VLAN 50. |
| SVI Vlan60 | None | None | NOT YET | 60 | Virtual Gateway for VLAN 60. |
| SVI Vlan70 | None | None | NOT YET | 70 | Virtual Gateway for VLAN 70. |
| SVI Vlan80 | None | None | NOT YET | 80 | Virtual Gateway for VLAN 80. |
| SVI Vlan90 | None | None | NOT YET | 90 | Virtual Gateway for VLAN 90. |
| SVI Vlan100 | None | None | NOT YET | 100 | Virtual Gateway for VLAN 100. |
| SVI Vlan110 | None | None | NOT YET | 110 | Virtual Gateway for VLAN 110. |
| SVI Vlan120 | None | None | NOT YET | 120 | Virtual Gateway for VLAN 120.|

### SRV_RTR_01 (Server Room - Router 1)
| Local Port | Connected Device | Remote Port | IPv4 Address | Purpose |
|---|---|---|---|---|

### SRV_RTR_02 (Server Room - Router 2)
| Local Port | Connected Device | Remote Port | IPv4 Address | Purpose |
|---|---|---|---|---|

### Logical Topology
<p align="center">
  <img src="./Logical_Topology.png" alt="Network Topology" width="1200">
</p>





