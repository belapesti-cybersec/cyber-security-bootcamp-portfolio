# Cisco Packet Tracer Notes

Cisco Packet Tracer is a lightweight network **simulator** (not a real OS emulator or live packet sniffer). It models Cisco IOS behaviour for building topologies, inspecting packet headers, and practising configurations safely.

## Views and Operating Modes
- **Logical View:** Clean topology diagram of icons and links for addressing, CLI setup, and routing tests.
- **Physical View:** City, building, and wiring-closet layout with physical racks, power, and cable distances.
- **Realtime Mode:** Packets flow immediately as on a live network.
- **Simulation Mode:** Pauses traffic so individual Protocol Data Units (PDUs) can be stepped through and inspected layer by layer (OSI / TCP-IP).

## GUI (`Config`) vs. `CLI` Configuration Tabs
- Changing settings in the `Config` tab prints the matching commands live in the **Equivalent IOS Commands** box at the bottom, bridging GUI clicks to real Cisco IOS syntax.
- The `Config` tab only covers basic setup (hostname, interface IP/mask, port state, basic static routes and VLANs).
- Security hardening, SSH, ACLs, port security, and `show` verification commands require the `CLI` tab (or a console cable via a PC *Terminal* app), and graded `.pka` activities often lock the `Config` tab.

## File Formats
- `.pkt` — Standard editable topology file used for custom labs and portfolio builds.
- `.pka` — Guided activity file with built-in instructions and automated grading (*Check Results*).
- `.pkz` — Compressed bundle containing a topology along with external media or background files.

## Built-In Sample Networks (`File → Open Samples`)
- The installation directory's `saves` folder ships with working reference `.pkt` topologies grouped by topic.
- Open a sample, switch to **Simulation** mode to trace real protocol flows.

## Common Cable Types
- **Copper Straight-Through (solid black line):** Connects unlike devices (PC ↔ switch, switch ↔ router).
- **Copper Cross-Over (dashed black line):** Connects like devices (switch ↔ switch, router ↔ router, PC ↔ router).
- **Console Cable (light blue):** Connects a PC serial/USB port to a device console port (*Terminal* app) for initial out-of-band setup before IP or SSH exists.
- **Automatically Choose Connection Type (lightning icon):** Picks the cable automatically during quick lab builds.

## Packet Tracer 9.2.0 Highlights
- **Security and logging:** Modern `RADIUS` and `TACACS+` (AAA), storm control, IPv6 RA Guard, `SNMPv3`, `syslog`, ACL hit logging, and `SFTP` file transfers.
- **Devices and fault diagnostics:** `C9200L` switch and `PT8200` router models, faulty-cable simulation with TDR cable diagnostics, plus improved interface error, `LLDP`, DHCP conflict, and IPv6 path checks.
- **Redundancy and OT:** `VRRP` and expanded `HSRP`, building on the 9.0 industrial/OT additions (`ISA-3000` firewall, `IE-3400` switch, `Cyber Observer`).
- **Version compatibility:** Newer releases generally open older `.pka`/`.pkt` activities, while older installations may not open `.pkt` files saved in `9.2.0`.

## Simulator vs. Emulator Limitations
- Only a subset of Cisco IOS commands is implemented, which covers entry-level networking and security labs well, though advanced commands may return errors.
- When full OS images are required later, network emulators such as GNS3, EVE-NG, or Cisco Modeling Labs (CML) fill that gap; for live traffic capture on real networks, use Wireshark.

## Simulator vs. Emulator Options
Only a subset of Cisco IOS commands is implemented in Packet Tracer, which covers entry-level networking and security labs well, though advanced commands may return errors.

| Tool | Cost | Node Limit | Engine |
| --- | --- | --- | --- |
| Packet Tracer | Free | None | Simulated Cisco model |
| CML-Free | Free | 5 active nodes | Real Cisco (`IOL`, `IOL-L2`, `ASAv`) + Linux |
| CML-Personal | $199 / year | 20 active nodes | Real Cisco + extra images |
| GNS3 / EVE-NG | Free base | None (GNS3) | Multi-vendor (bring your own images) |

- **CML-Free caveat:** Does not support VirtualBox; it requires VMware Workstation (or ESXi / Proxmox) and significantly more RAM and disk space than Packet Tracer.
- **Live traffic capture:** Use **Wireshark** when capturing and inspecting packets on real network interfaces.

## NetAcad Security Lab VMs
- **Cybersecurity LabVM Workstation:** Pre-built Linux practice workstation bundling core networking, log analysis, and security tools (including Wireshark).
- **Ethical Hacker Kali Linux:** Offensive security testing distribution used strictly inside isolated virtual labs against authorised targets.

## Hypervisors: VirtualBox vs. Proxmox VE
- **VirtualBox (Type-2 / hosted):** Installs as an application on top of Windows or Linux. Best for running NetAcad lab VMs on a primary laptop without modifying the host OS.
- **Proxmox VE (Type-1 / bare-metal):** Debian-based hypervisor installed directly on dedicated hardware and managed over a browser on port `8006`. Supports `QEMU/KVM` virtual machines, lightweight `LXC` containers, virtual bridges (`vmbr0`), VLAN/SDN networking, built-in firewalling, and snapshots (`vzdump` backups).
