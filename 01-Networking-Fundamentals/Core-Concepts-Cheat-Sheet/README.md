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
