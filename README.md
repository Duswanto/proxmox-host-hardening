# Proxmox Host Hardening

A practical hardening case study: four Proxmox VE hypervisor hosts on an office
LAN — some of them originally reachable from the public internet — audited,
closed to the outside world, and brought under one repeatable security
standard, host by host, without losing a single running virtual machine.

> Sanitized portfolio case study. Hosts are renamed host-a, host-b, host-c and
> host-d. No real hostnames, addresses, domains, credentials, or user data are
> included. Configuration files are examples with placeholder values.

## The problem

The virtualization hosts had grown organically over the years. Some carried a
second network interface with a public address, so SSH and the Proxmox web UI
were reachable from the internet and collecting constant brute-force attempts.
Management access relied on passwords, there was no host firewall policy worth
the name, no two-factor authentication on the web UI, updates were behind,
and nobody could say with confidence whether the internet exposure had ever
been successfully used.

A hypervisor is the worst possible thing to leave exposed: whoever owns the
host owns every virtual machine on it.

## The solution

Audit first, then fix in approved groups, verifying from the administrator's
own seat after every group:

1. **Audit** — read-only inventory of interfaces, listening services, accounts,
   login history, update state, and signs of compromise before touching
   anything.
2. **Contain** — host firewall: management ports (SSH, web UI) accepted only
   from the office LAN and a private overlay network (tailnet), default DROP
   for everything else. The unused public bridge is brought down and the
   physical public-IP cable is unplugged and verified no-carrier.
3. **Authenticate** — SSH key-only with an explicit allow-list (the key is
   proven from the admin seat *before* password login is disabled), root and
   admin passwords rotated, TOTP two-factor authentication on the web UI with
   recovery keys, unused admin accounts disabled, fail2ban installed with
   ban/unban actually tested.
4. **Update safely** — package updates staged update-only first; the reboot
   happens later, in a planned window, with graceful VM shutdown and the
   worst case stated up front: if the host fails to boot, someone needs
   physical console access.
5. **Private access** — every host joins the tailnet with DNS acceptance off
   (so internal names keep resolving on the LAN), key expiry disabled, and a
   real HTTPS certificate for the web UI under its tailnet name, renewed
   monthly by a timer. Host DNS points at the internal domain controllers.
6. **Verify** — after each group: firewall rules, SSH key login, fail2ban,
   web UI with TOTP, VM state, and reachability from the admin's seat and
   from outside.

## Key features

- Four hosts (Proxmox VE 8.4 and 9.3) hardened to one standard, in a fixed
  order, one host fully verified before the next begins.
- Zero management surface on the public internet: no SSH, no web UI, no
  port forwarding — LAN and tailnet only.
- Key-only SSH with `AllowUsers`, fail2ban, rotated passwords, TOTP 2FA with
  recovery keys, unused accounts disabled.
- Physical-layer verification: the public-IP cable was unplugged and the
  interface confirmed no-carrier, not just firewalled.
- A mystery solved on the way: apparent "attacks" coming from a LAN address
  turned out to be internet probing NAT-ed through a decommissioned legacy
  firewall that was still powered on. Root-caused, powered off, verified
  unreachable.
- Staged updates with an explicit worst case and a planned reboot window;
  VMs shut down gracefully and verified running again afterwards.
- Config backup before every change group; every group approved with its
  exact scope before execution.

## Tech stack

| Layer | Technology |
| --- | --- |
| Hypervisor | Proxmox VE 8.4 / 9.3 (QEMU/KVM) |
| Host firewall | Proxmox VE firewall (nftables), default DROP |
| Remote access | Tailscale overlay network, `accept-dns=false` |
| SSH | OpenSSH, key-only, `AllowUsers` |
| Brute-force defence | fail2ban (ban/unban tested) |
| Web UI auth | Password + TOTP 2FA with recovery keys |
| Certificates | Let's Encrypt via tailnet names, monthly renewal timer |
| DNS | Internal domain controllers |
| Backup | Config backup before each change group; VM backup schedules per VM |

## Architecture

```
Internet ──✕── (public interface down, cable unplugged, verified no-carrier)

Admin seat ──LAN──────────────┐
                               ├──> Host firewall (default DROP)
Admin anywhere ──tailnet──────┘      allow 22 / 8006 from LAN + tailnet only
                                            │
                          ┌─────────────────┼─────────────────┐
                          v                 v                 v
                       host-a            host-b            host-c / host-d
                    (PVE 8.4)           (PVE 9.3)          (PVE 8.4 / 9.3)
                          │                 │                 │
                        VMs               VMs               VMs
```

Details: [docs/topology.md](docs/topology.md)

## Project journey

Work proceeded in numbered groups per host, each approved with its exact
scope, each preceded by a config backup:

- **G0 — Audit.** Read-only: interfaces, services, accounts, login history,
  updates, compromise indicators. Result: no malware or backdoor found, no
  successful internet login in the logs — exposure was real, exploitation
  was not found.
- **G1 — Contain.** Host firewall on (management from LAN + tailnet only,
  default DROP), unused public bridge/interface down, rpcbind off. Verified
  from the admin seat and from outside.
- **G2 — SSH.** Key installed and proven first, then key-only login with
  `AllowUsers`; fail2ban installed and a real ban/unban cycle tested.
- **G3 — Accounts.** Root/admin passwords rotated, TOTP 2FA for the web UI
  root account with recovery keys, logout/login tested, unused admin
  account disabled. The physical public-IP cable was unplugged in this
  phase and the interface verified no-carrier; the legacy-firewall mystery
  was root-caused and the device powered off.
- **G4 — Updates.** Split in two at the owner's decision: stage 1
  update-only, no reboot, VMs kept running; stage 2 reboot in a planned
  window with graceful VM shutdown, worst case (physical console) stated
  before approval. All VMs verified running afterwards.
- **G5 — Tailnet & DNS.** Tailscale on every host with `accept-dns=false`,
  key expiry disabled, host DNS pointed at the internal domain controllers.
- **G6 — Certificates & backup.** HTTPS certificates for the web UI under
  tailnet names with a monthly renewal timer; VM backup schedules defined
  per VM as new guests are created.
- **G7 — Final verification.** Seat verification of the web UI (no browser
  warning, TOTP prompt) and key SSH to every host, final documentation.

By the end of December 2026 all four hosts were hardened through the account
phase, with updates, certificates and verification following the same
pattern; remaining items are per-VM backup schedules for new guests and the
final documentation pass.

## Results and verification

- Management ports answer only on the LAN and the tailnet; from the internet
  the hosts are silent.
- SSH password login refused; key login verified from the admin seat on
  every host.
- fail2ban ban and unban both demonstrated, not just installed.
- Web UI requires TOTP; recovery keys created and stored by the owner.
- Public interface confirmed down at the physical layer (no carrier).
- After staged updates and planned reboots, every VM that should run was
  verified running, with the same firewall/SSH/fail2ban/tailnet posture.
- The apparent LAN-side attack source was explained and eliminated: a
  decommissioned firewall still powered on, NAT-ing internet probes into
  the LAN.

Verification notes: [docs/verification.md](docs/verification.md) ·
Example output: [docs/verification-output.md](docs/verification-output.md)

## Repository structure

```
proxmox-host-hardening/
├── README.md
├── SECURITY.md
├── .gitignore
├── docs/       # audit, plan, implementation, verification, topology, lessons
├── configs/    # sanitized configuration examples (placeholders only)
└── images/     # screenshot checklist (add redacted images here)
```

## Deployment overview

This is a case-study repository, not an installer. The order that worked in
production is documented in [docs/hardening-plan.md](docs/hardening-plan.md):
audit → contain → SSH → accounts → staged updates → tailnet/DNS →
certificates/backup → final verification, one host at a time, with a config
backup and an exact-scope approval before each group.

## Topology, verification, and lessons

- [Topology diagram](docs/topology.md)
- [Verification output examples](docs/verification-output.md)
- [Lessons learned](docs/lessons-learned.md)
- [Reusable checklist](docs/reusable-checklist.md)

## Screenshots

Redacted screenshots belong in [images/](images/). Internal addresses, host
names, VM names, and account names must be masked before publishing.

## Author

Duswanto — IT infrastructure, automation, and data dashboards. [GitHub](https://github.com/duswanto) · [Portfolio](https://danto-portfolio.iternal-work.workers.dev/)
