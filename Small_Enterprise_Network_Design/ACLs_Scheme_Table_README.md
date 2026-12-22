## Named Access Control Lists (ACL) Configuration
### ACL Name - BLK_GST_TO_FILE 
Device = SRV_DSW_01 \n
Port = SVI VLAN20\n
Direction = inside\n
Purpose = Block the hosts from the GUEST_WIFI access to the FILE Server.\n
| Source Network | Destination Network | Protocol | Action |
|---|---|---|---|
| 192.168.1.64/26 | 192.168.2.19 | IP | DENY |
| ANY | ANY | ALL | PERMIT | 
