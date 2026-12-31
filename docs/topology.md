# Topology

Management access after hardening. The public path is removed, not filtered:
the public interface is down in configuration and its cable is unplugged.

```mermaid
flowchart TD
    Internet["Public internet"]
    AdminLAN["Admin seat<br/>(office LAN)"]
    AdminRemote["Admin anywhere<br/>(tailnet)"]
    FW["Host firewall<br/>default DROP<br/>allow 22 / 8006 from LAN + tailnet"]

    Internet -. "no route: interface down,<br/>cable unplugged, no carrier" .-x FW
    AdminLAN --> FW
    AdminRemote --> FW

    FW --> A["host-a<br/>Proxmox VE 8.4"]
    FW --> B["host-b<br/>Proxmox VE 9.3"]
    FW --> C["host-c<br/>Proxmox VE"]
    FW --> D["host-d<br/>Proxmox VE"]

    A --> VA["VMs"]
    B --> VB["VMs"]
    C --> VC["VMs"]
    D --> VD["VMs"]

    A -. "DNS" .-> DC["Internal domain<br/>controllers"]
    B -. "DNS" .-> DC
    C -. "DNS" .-> DC
    D -. "DNS" .-> DC
```

Notes:

- Every host is reached the same way: SSH key or web UI with TOTP, from the
  LAN or the tailnet. There is no per-host special path to remember.
- `accept-dns=false` on the tailnet keeps internal name resolution on the
  LAN, so short server names keep meaning what the office expects.
- The web UI certificate matches the tailnet name; LAN-address access still
  warns, by design.
- Guests keep their own network policy; this diagram is about the hosts.
