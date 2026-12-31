# Implementation notes

Sanitized notes on how each group was carried out. Values are placeholders;
see `configs/` for example files.

## G1 — Contain

- Enabled the Proxmox VE host firewall with input policy DROP.
- Allowed TCP 22 (SSH) and 8006 (web UI) only from `<lan-subnet>` and the
  tailnet address range; everything else falls to the default DROP.
- Brought the unused public bridge/interface down in configuration, so it
  stays down across reboots.
- Disabled rpcbind (nothing on the hosts needed it).
- Verified: management reachable from the admin seat on the LAN; silent
  from outside; VMs unaffected.

## G2 — SSH and fail2ban

- Installed the admin's public key and proved a fresh key login in a second
  session **before** changing authentication settings.
- Set `PasswordAuthentication no`, `PermitRootLogin prohibit-password`
  (or key-only root where the workflow required it), and `AllowUsers`
  naming only the accounts that should ever log in.
- Installed fail2ban with an SSH jail; tested by deliberately failing
  logins from a test address, confirming the ban, then unbanning.

## G3 — Accounts and the physical layer

- Rotated root and admin OS passwords; changed the web UI admin password.
- Enabled TOTP two-factor authentication for the web UI root account and
  generated recovery keys, stored by the owner outside the hosts.
- Tested logout/login with TOTP for both the root and admin web accounts.
- Disabled the unused admin account rather than deleting it, so the change
  is reversible and auditable.
- Unplugged the physical public-IP cable; verified the interface reported
  no carrier and that VMs and the firewall were unaffected.
- Root-caused the "attacks from a LAN address": a decommissioned legacy
  firewall was still powered on and NAT-ing internet probes. Powered it
  off and verified it unreachable; the apparent attacks stopped.

## G4 — Staged updates

- Stage 1 (remote, early morning): config backup, then `dist-upgrade`
  update-only — no reboot. The running kernel stayed the old one, VMs kept
  running with the same PIDs, and firewall/SSH/fail2ban/tailnet/web UI were
  re-verified.
- Stage 2 (planned window, admin on site): graceful VM shutdown, host
  reboot into the new kernel, then verification — kernel and PVE version,
  firewall, public interface still down, SSH key login, fail2ban, tailnet,
  web UI, and every VM back to its expected state. A guest that failed to
  auto-start because of a missing installer ISO was restored by the admin
  and re-verified.
- The worst case was stated before approval: if the host fails to boot,
  recovery needs physical console access, so stage 2 waits until someone
  is in the building.

## G5 — Tailnet and DNS

- Joined every host to the tailnet with `accept-dns=false`, so short
  internal names keep resolving through the LAN, not the overlay.
- Disabled tailnet key expiry for the hosts (server machines must not fall
  off the management network because a key aged out); access is still
  governed by tailnet ACLs and key-only SSH.
- Pointed host DNS at the internal domain controllers.

## G6 — Certificates and backup

- Issued Let's Encrypt certificates for the web UI under each host's
  tailnet name and installed them in Proxmox; a monthly systemd timer
  renews and reloads. The certificate is valid for the tailnet name —
  opening the UI by LAN address still warns, which is expected and
  documented for the admin.
- Defined VM backup schedules per guest as new VMs are created (daily for
  busy guests, less often for quiet ones, with retention), plus a daily
  image-level backup for the most important guest. Off-host backup targets
  remain an owner decision.

## G7 — Final verification

- From the admin seat: web UI by tailnet name with no browser warning and
  a TOTP prompt; key SSH to every host; VM inventory matches expectations.
- Final-state documentation written and stored with the project files.
