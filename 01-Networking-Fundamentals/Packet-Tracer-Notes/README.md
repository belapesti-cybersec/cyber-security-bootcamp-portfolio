# Cisco Packet Tracer Notes

Cisco Packet Tracer is a lightweight network **simulator** (not a real OS emulator or live packet sniffer). It models Cisco IOS behaviour for building topologies, inspecting packet headers, and practising configurations safely.

## Views and Operating Modes
- **Logical View:** Clean topology diagram of icons and links for addressing, CLI setup, and routing tests.
- **Physical View:** City, building, and wiring-closet layout with physical racks, power, and cable distances.
- **Realtime Mode:** Packets flow immediately as on a live network.
- **Simulation Mode:** Pauses traffic so individual Protocol Data Units (PDUs) can be stepped through and inspected layer by layer (OSI / TCP-IP).

## File Formats
- `.pkt` — Standard editable topology file used for custom labs and portfolio builds.
- `.pka` — Guided activity file with built-in instructions and automated grading (*Check Results*).
- `.pkz` — Compressed bundle containing a topology along with external media or background files.

## Common Cable Types
- **Copper Straight-Through (solid black line):** Connects unlike devices (PC ↔ switch, switch ↔ router).
- **Copper Cross-Over (dashed black line):** Connects like devices (switch ↔ switch, router ↔ router, PC ↔ router).
- **Console Cable (light blue):** Connects a PC serial/USB port to a device console port (*Terminal* app) for initial out-of-band setup before IP or SSH exists.
- **Automatically Choose Connection Type (lightning icon):** Picks the cable automatically during quick lab builds.

## Simulator vs. Emulator Limitations
- Only a subset of Cisco IOS commands is implemented, which covers entry-level networking and security labs well, though advanced commands may return errors.
- When full OS images are required later, network emulators such as GNS3, EVE-NG, or Cisco Modeling Labs (CML) fill that gap; for live traffic capture on real networks, use Wireshark.
