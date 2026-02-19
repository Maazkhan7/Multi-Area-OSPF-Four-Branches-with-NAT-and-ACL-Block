<div align="center">

# Multi-Area OSPF: Four Branches, NAT and One Blocked Branch

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

Every branch has its own OSPF area, and all of them meet in area 0. The central router is also the ISP edge, where PAT serves three branches and an ACL line keeps the fourth out.

| Item | Detail |
|---|---|
| **Lab date** | 20 February 2026 |
| **Routing** | OSPF area 0 plus areas 1, 2, 3 and 4 |
| **Branches** | 192.168.1.0, 192.168.2.0, 192.168.3.0 and 192.168.4.0 |
| **Edge** | PAT overload, inside on four serial links |
| **Web server** | 200.100.100.2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### ABR route table

Branch networks appear as `O IA`, inter-area routes.

![ABR route table](01-abr-route-table.png)

### OSPF inter area routes

5.1.1.0 is reachable over four equal-cost paths.

![OSPF inter area routes](02-ospf-inter-area-routes.png)

### NAT translations and ACL

Three branches are translated, and the deny line for 192.168.4.0 has a match.

![NAT translations and ACL](03-nat-translations-and-acl.png)

### NAT statistics

Four inside serial interfaces, one outside interface.

![NAT statistics](04-nat-statistics.png)

### Ping between branches

Branch-to-branch ping still works for every branch, including the blocked one.

![Ping between branches](05-ping-between-branches.png)

### Web page

The web server opened from a permitted branch.

![Web page](06-web-page.png)

## Key Takeaways

- `O IA` means the route crossed an area border through an ABR.
- Blocking a network from NAT does not stop inside traffic. Only the path to the outside is affected.
- OSPF installs up to four equal-cost paths by default, and this lab shows exactly four.

## Files

| File | Description |
|---|---|
| `Multi-Area-OSPF-Four-Branches-with-NAT-and-ACL-Block.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-abr-route-table.png` to `06-web-page.png` | Verification screenshots |

*Lab completed on 20 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
