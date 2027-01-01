## Multi-Branch Enterprise Network with Site-to-Site IPsec VPN on GNS3 and Packet Tracer.
NexusPoint BPO Solutions is a Philippine-based BPO company with a total of 525 employees distributed across four office locations.
| Department | Quezon City (HQ) | Makati | Cebu | Davao |
|---|---|---|---|---|
| Management | 10 | 5 | 5 | 5 |
| IT | 15 | 5 | 5 | 5 |
| HR | 10 | 3 | 3 | 3 |
| Finance | 10 | 2 | 2 | 2 |
| Operations / Agents | 35 | 100 | 150 | 150 |
| Total | 80 | 115 | 165 | 165 |

### WAN Addressing Plan - ISP-facing connections and WAN links.
| Network | Usable Host Range | Description |
|---|---|---|
| 10.0.0.0/30 | 10.0.0.1 - 10.0.0.2 | QC HQ to GLOBE ISP. |
| 10.0.0.4/30 | 10.0.0.5 - 10.0.0.6 | Makati Branch to GLOBE ISP. |
| 10.0.0.8/30 | 10.0.0.9 - 10.0.0.10 |Davao Branch to GLOBE ISP. |
| 10.0.0.12/30 | 10.0.0.13 - 10.0.0.14 | Cebu Branch to GLOBE ISP. |
| 10.0.0.16/30 | 10.0.0.17 - 10.0.0.18 | QC HQ to CONVERGE ISP. |
| 10.0.0.20/30 | 10.0.0.21 - 10.0.0.22 | Makati Branch to CONVERGE ISP. |
| 10.0.0.24/30 | 10.0.0.25 - 10.0.0.26 | Davao Branch to CONVERGE ISP. |
| 10.0.0.28/30 | 10.0.0.29 - 10.0.0.30 | Cebu Branch to CONVERGE ISP. |
| 10.0.0.32/30 | 10.0.0.33 - 10.0.0.34 | GLOBE ISP to CONVERGE ISP. |

### Address Block Allocation
| Location | Employees | Block | Usable Address |
|---|---|---|---|
| Quezon City HQ | 80 | 192.168.0.0/22 | 1022 |
| Makati Branch | 115 | 192.168.4.0/22 | 1022 |
| Davao Branch | 165 | 192.168.8.0/22 | 1022 |
| Cebu Branch | 165 | 192.168.12.0/22 | 1022 |

### Subnetting Scheme - Quezon City HQ
| VLAN ID | Subnet Name |	Network	| Usable Host Range	| Gateway |
|---|---|---|---|---|
| 10 | GUEST_WIFI | 192.168.0.0/25 | 192.168.0.1 - 192.168.0.126 | 192.168.0.1 |
| 11 | EMPLOYEE_WIFI | 192.168.0.128/25 | 192.168.0.129 - 192.168.0.254 | 192.168.0.129 |
| 12 | VOICE | 192.168.1.0/25 | 192.168.1.1 - 192.168.1.126 | 192.168.1.1 |
| 13 | AGENTS | 192.168.1.128/26 | 192.168.1.129 - 192.168.1.190 | 192.168.1.129 |
| 14 | IT | 192.168.1.192/27 | 192.168.1.193 - 192.168.1.222 | 192.168.1.193 |
| 15 | MANAGEMENT | 192.168.1.224/27 | 192.168.1.225 - 192.168.1.254 | 192.168.1.225 |
| 16 | HR | 192.168.2.0/27 | 192.168.2.1 - 192.168.2.30 | 192.168.2.1 |
| 17 | FINANCE | 192.168.2.32/27 | 192.168.2.33 - 192.168.2.46 | 192.168.2.33 |
| 18 | NET_MANAGEMENT | 192.168.2.64/28 | 192.168.2.65 - 192.168.2.78 | 192.168.2.65 |
| 19 | SERVERS | 192.168.2.80/28 | 192.168.2.81 - 192.168.2.94 | 192.168.2.81 |
| 20 | TRANSPORT | 192.168.2.96/29 | 192.168.2.97 - 192.168.2.102 | 192.168.2.97 |

### Subnetting Scheme - Makati Branch
| VLAN ID | Subnet Name |	Network	| Usable Host Range	| Gateway |
|---|---|---|---|---|

### Subnetting Scheme - Cebu Branch
| VLAN ID | Subnet Name |	Network	| Usable Host Range	| Gateway |
|---|---|---|---|---|

### Subnetting Scheme - Davao Branch
| VLAN ID | Subnet Name |	Network	| Usable Host Range	| Gateway |
|---|---|---|---|---|


