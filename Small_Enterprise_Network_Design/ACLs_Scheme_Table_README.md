## Named Access Control Lists (ACL) Configuration
### ACL 01 - BLK_GST_TO_FILE 
| Configuration | Details |
|---|---|
| Device | SRV_DSW_01 |
| Port | SVI VLAN20 |
| Direction | inside |
| Purpose | Block the hosts from the GUEST_WIFI access to the FILE Server. |
#### ACL Rules
| # | Source Network | Destination Network | Protocol | Action |
|---|---|---|---|---|
| 10 | 192.168.1.64/26 | 192.168.2.19 | IP | DENY |
| 20 | ANY |ANY | ALL | PERMIT | 
