# Supplementary Networking & Security Notes

Side notes extending core Module 1 topics with practical identification and ISP addressing context.

## AIDC: RFID vs. Offline Barcodes and QR Codes
Automatic Identification and Data Capture (**AIDC**) covers both radio-based tags and printed optical codes. They solve the same identification problem, but carry very different network and security profiles.

| Feature | RFID (`125 kHz` / `13.56 MHz` / UHF) | Offline Optical (`Barcode`, `DataMatrix`, `QR`) |
| --- | --- | --- |
| Medium | Radio waves (no line of sight needed) | Printed pattern (optical scan required) |
| Power | Passive (powered by reader) or active (battery) | None (purely static data) |
| Network endpoint | The networked reader / controller | The handheld scanner or terminal, not the label |
| Main risks | Cloning, eavesdropping, replay, tracking | Photocopying, sticker replacement (*quishing*), input injection |

- **Packet Tracer scope:** Packet Tracer includes logical IoT components (`RFID Reader` and `RFID Card`) connected to an IoT Server or Home Gateway to model rule-based access control. It does not simulate RF physics, signal interception, or card cryptography.
- **Scanner input security:** Many handheld barcode scanners act as USB keyboards (*HID mode*), typing decoded text straight into an application. Treat scanned values as untrusted input, store only opaque reference IDs (never secrets or personal data), and pair physical badges with encrypted standards or a secondary factor (such as a PIN).

## Carrier-Grade NAT (CGNAT / RFC 6598)
Because public IPv4 space is exhausted, ISPs often place subscribers behind a shared NAT layer instead of assigning each home router a unique public IPv4 address.

- **Shared address pool (not RFC 1918):** Only `100.64.0.0/10` (`100.64.0.0` – `100.127.255.255`, RFC 6598 *Shared Address Space*) is reserved for ISP CGNAT; `100.0.0.0` – `100.63.255.255` and `100.128.0.0` – `100.255.255.255` remain normal public IPv4 space. Separating this block from RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) avoids routing overlap with subscriber LANs (mesh VPNs such as Tailscale also reuse it for the same reason).
- **Quick detection:** Compare the router's WAN IPv4 address against a public "what is my IP" lookup. If they differ, or the WAN address falls inside `100.64.0.0/10`, CGNAT is active.
- **Inbound reachability:** Outbound traffic works normally, while inbound connections and standard port forwarding fail because the shared public IPv4 is not mapped exclusively to one subscriber.
- **Security and SOC impact:** CGNAT blocks unsolicited inbound scans by side effect, but gives no protection against outbound malware or phishing. In log investigations, a shared public IPv4 alone does not identify one subscriber without the **source port** and an accurate **NTP-synchronised timestamp**.
- **Legitimate remote access:** Request a dedicated public IPv4 or native IPv6 from the ISP, or use an outbound encrypted tunnel (such as WireGuard, Tailscale, or Cloudflare Tunnel) rather than opening inbound ports.

## Outbound Encrypted Tunnels Behind CGNAT
Instead of opening inbound router ports (which CGNAT blocks anyway), an internal host initiates an encrypted outbound tunnel and receives traffic back through that established session.

| Tool | Mechanism | Best Fit |
| --- | --- | --- |
| WireGuard | Lightweight modern VPN protocol (`UDP`) | Direct tunnels when at least one peer has a reachable public IP |
| Tailscale | Mesh VPN built on WireGuard with NAT traversal and `DERP` relays | Private access between your own devices behind CGNAT (`100.64.0.0/10`) |
| Cloudflare Tunnel | Outbound connector (`cloudflared`) to Cloudflare edge servers | Publishing web apps without opening inbound router ports |

- **Attack-surface trade-off:** For a private homelab, a mesh VPN like Tailscale keeps services visible only to authenticated devices rather than exposing endpoints to the public internet.
- **SOC perspective (dual-use technique):** Threat actors rely on the same outbound-first pattern for reverse shells and command-and-control (C2) channels. Unexpected `cloudflared` binaries or unauthorised VPN clients on corporate workstations warrant investigation.
