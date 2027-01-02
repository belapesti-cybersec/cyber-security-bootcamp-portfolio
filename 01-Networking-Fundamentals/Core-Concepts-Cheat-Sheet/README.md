# Networking Essentials — Core Concepts Cheat Sheet

## Module 1: Data & Transmission
- **Personal data types:**
  - **Volunteered:** Provided intentionally by the user (forms, posts, sign-ups).
  - **Observed:** Captured automatically from activity (raw transactions, IP logs, GPS points).
  - **Inferred:** Derived by analysing volunteered and observed data (spending habits, risk scores, profiles).
- **Encoding basics:** `1 byte = 8 bits` (`0`–`255`). Standard `ASCII` uses 7 bits (`0`–`127`); `0`–`31` are control characters (such as `CR` `13` and `LF` `10`).
- **Transmission units:** Network speeds use base-`1000` SI prefixes and bits (`bps`, `kbps`, `Mbps`, `Gbps`), unlike binary memory sizes (`1024`, `KiB`/`MiB`). Divide `Mbps` by `8` for theoretical `MB/s` (e.g., `200 Mbps = 25 MB/s` before protocol overhead).
- **Performance metrics:**
  - **Bandwidth:** Theoretical maximum link capacity (`bps`).
  - **Throughput:** Actual data transferred over time (`bps`), always lower than bandwidth due to overhead, congestion, and loss.
  - **Latency:** Delay / round-trip travel time (`ms`).

## Module 2: Network Components, Types, and Connections
- **Hosts and roles:** Directly connected devices are `hosts`; installed software determines whether a host acts as a client, a server, or both.
- **Peer-to-Peer (`P2P`):** Easy, cheap, and low-complexity for simple file/printer sharing, but lacks centralised administration and security, does not scale, and slows under load.
- **Infrastructure hardware categories:** `end devices` (hosts, including networked barcode scanners and card readers), `intermediate devices` (switch, router, AP), and `network media` (cables plus invisible wireless waves).
- **ISP & home connection:** Hierarchical ISPs link over a fibre-optic backbone. A home wireless integrated router combines routing, switching, wireless AP, local IP assignment, and basic security; ISP access options include cable, `DSL`, cellular, satellite, and dial-up.
- **Historical context:** Ethernet began at Xerox PARC in `1973` (`IEEE 802.3`) to share local cabling and printers, while Cisco (`1984`, Stanford origins) popularised multiprotocol routing between separate LANs. Early competitors such as IBM Token Ring, `FDDI`, Novell `IPX/SPX`, and AppleTalk were gradually replaced as legacy telecom, cable, and broadcast backbones converged onto shared `IP` infrastructure (with Ethernet typically running inside LANs and provider fibre backhaul rather than over coax or cellular air interfaces).
