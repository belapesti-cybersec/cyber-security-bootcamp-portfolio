# Binary Subnetting Notes

Subnetting becomes much clearer when approached in binary first rather than memorising decimal mask values.

## Vertical Split Line Method (`|`)
- The CIDR prefix length defines how many bits from the left belong to the network (`1`s in the subnet mask).
- Drawing a vertical split line (`|`) separates fixed network bits (left) from host bits (right):
  - **Network ID:** Keep bits left of `|`, set all host bits to `0`.
  - **Broadcast Address:** Keep bits left of `|`, set all host bits to `1`.
  - **Usable Hosts:** `2^n - 2` (where `n` is the number of host bits right of `|`).

## Example: `/26` Mask (`255.255.255.192`)
Fourth octet split (2 network bits | 6 host bits, block size `64`):

- Mask:      `11 | 000000` (`128 + 64 = 192`)
- Network:   `00 | 000000` (`.0`)
- Broadcast: `00 | 111111` (`.63`)
- Usable:    `.1` – `.62` (`62` hosts)

## Private IPv4 Ranges (RFC 1918)
- `10.0.0.0/8` (`10.0.0.0` – `10.255.255.255`)
- `172.16.0.0/12` (`172.16.0.0` – `172.31.255.255`)
- `192.168.0.0/16` (`192.168.0.0` – `192.168.255.255`)

## Special-Use & Non-Routable Ranges
- `0.0.0.0/8` — "This" network
- `100.64.0.0/10` — Carrier-Grade NAT (RFC 6598)
- `127.0.0.0/8` — Loopback
- `169.254.0.0/16` — Link-Local / APIPA (RFC 3927)
- `255.255.255.255/32` — Limited broadcast
- `224.0.0.0/4` (Class D multicast) and `240.0.0.0/4` (Class E reserved)
