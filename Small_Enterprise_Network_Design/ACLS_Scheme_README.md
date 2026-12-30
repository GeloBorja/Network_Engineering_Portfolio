## Named Access Control Lists (ACL) Configuration
### 1.Extended ACL - BLK_GST_TO_FILE 
| Configuration | Details |
|---|---|
| Device | SRV_DSW_01 |
| Port | SVI VLAN20 |
| Direction | inside |
| Purpose | Block the hosts from the GUEST_WIFI access to the FILE Server. |
####   ACL Rules
| # | Source Network | Destination Network | Protocol | Port | Action |
|---|---|---|---|---|---|
| 10 | 192.168.1.64/26 | 192.168.2.19 | TCP | 21 | DENY |
| 20 | 192.168.1.64/26 | 192.168.2.19 | TCP | 20 | DENY |
| 30 | ANY | ANY | IP | - | PERMIT | 

### 2.Extended ACL - BLK_EXT_TO_FILE
| Configuration | Details |
|---|---|
| Devices | SRV_RTR_01, SRV_RTR_02 |
| Port | G0/0, G0/0 |
| Direction | inside, inside |
| Purpose | Block external networks access to the FILE Server. |

####   ACL Rules
| # | Source Network | Destination Network | Protocol | Port | Action |
|---|---|---|---|---|---|
| 10 | ANY | 192.168.2.19 | IP | - | DENY |
| 20 | ANY | ANY | IP | - | PERMIT | 

### 3.Standard ACL - MNGMT_IT_ONLY
| Configuration | Details |
|---|---|
| Devices | SRV_RTR_01, SRV_RTR_02, SRV_DSW_01, SRV_ASW_01, SRV_ASW_02 |
| Port | VTY Lines 0 - 15 |
| Direction | inside |
| Purpose | Only allow members of the IT department remote configuration access. |

####   ACL Rules
| # | Source Network | Action |
|---|---|---|
| 10 | 192.168.1.224/28 | DENY |
| 20 | ANY | DENY | 

### 4. Standard ACL - PRIV_TO_PUB
| Configuration | Details |
|---|---|
| Devices | SRV_RTR_01, SRV_RTR_02 |
| Port | G0/1, G0/1|
| Direction | inside |
| Purpose | Translates all of the private IP addresses to the assigned public IP addresses of both ISPs.  |

####   ACL Rules
| # | Source Network | Action |
|---|---|---|
| 10 | 192.168.0.0 /16 | PERMIT |
| 20 | ANY | DENY | 
