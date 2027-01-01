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

- **Shared address pool:** The subscriber router's WAN interface receives an address from `100.64.0.0/10` (`100.64.0.1` – `100.127.255.254`, RFC 6598) rather than a globally routable IPv4 address.
- **Quick detection:** Compare the router's WAN IPv4 address against a public "what is my IP" lookup. If they differ, or the WAN address falls inside `100.64.0.0/10`, CGNAT is active.
- **Inbound reachability:** Outbound traffic works normally, while inbound connections and standard port forwarding fail because the shared public IPv4 is not mapped exclusively to one subscriber.
- **Security and SOC impact:** CGNAT blocks unsolicited inbound scans by side effect, but gives no protection against outbound malware or phishing. In log investigations, a shared public IPv4 alone does not identify one subscriber without the **source port** and an accurate **NTP-synchronised timestamp**.
- **Legitimate remote access:** Request a dedicated public IPv4 or native IPv6 from the ISP, or use an outbound encrypted tunnel (such as WireGuard, Tailscale, or Cloudflare Tunnel) rather than opening inbound ports.
