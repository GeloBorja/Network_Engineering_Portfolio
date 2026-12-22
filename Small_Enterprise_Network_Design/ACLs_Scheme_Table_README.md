## Named Access Control Lists (ACL) Configuration
### ACL 01 - BLK_GST_TO_FILE 
| Configuration | Details |
|---|---|
| Device | SRV_DSW_01 |
| Port | SVI VLAN20 |
| Direction | inside |
| Purpose | Block the hosts from the GUEST_WIFI access to the FILE Server. |
#### ACL Rules
| # | Source Network | Destination Network | Protocol | Port | Action |
|---|---|---|---|---|---|
| 10 | 192.168.1.64/26 | 192.168.2.19 | TCP | 21 | DENY |
| 20 | 192.168.1.64/26 | 192.168.2.19 | TCP | 20 | DENY |
| 30 | ANY | ANY | IP | - | PERMIT | 

### ACL 02 - BLK_EXT_TO_FILE
| Configuration | Details |
|---|---|
| Device | SRV_RTR_01, SRV_RTR_02 |
| Port | G0/0, G0/0 |
| Direction | inside, inside |
| Purpose | Block external networks access to the FILE Server. |

#### ACL Rules
| # | Source Network | Destination Network | Protocol | Port | Action |
|---|---|---|---|---|---|
| 10 | ANY | 192.168.2.19 | IP | - | DENY |
| 20 | ANY | ANY | IP | - | PERMIT | 
