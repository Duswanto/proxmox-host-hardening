# Reusable checklist: hardening a Proxmox VE host

For the next host, or the next office. Work top to bottom; back up config
before each section and verify from the admin seat after it.

## G0 — Audit (read-only)

- [ ] Interfaces and addresses listed; any public address identified
- [ ] Listening services inventoried; unneeded ones noted
- [ ] Local + Proxmox accounts listed; unused accounts identified
- [ ] Login history checked for successful external logins
- [ ] Update state checked (packages and kernel)
- [ ] Compromise indicators checked (unknown accounts, cron, binaries)

## G1 — Contain

- [ ] Host firewall enabled, input policy DROP
- [ ] SSH (22) and web UI (8006) allowed from LAN + tailnet only
- [ ] Unused public bridge/interface down in configuration
- [ ] rpcbind and other unneeded services disabled
- [ ] Verified: reachable from admin seat, silent from outside, VMs fine

## G2 — SSH and fail2ban

- [ ] Admin public key installed; fresh key login proven
- [ ] `PasswordAuthentication no`; `AllowUsers` set
- [ ] fail2ban installed; ban and unban both tested

## G3 — Accounts and physical layer

- [ ] Root/admin passwords rotated
- [ ] TOTP 2FA on web UI; recovery keys stored by owner
- [ ] Logout/login with TOTP tested
- [ ] Unused admin accounts disabled (not deleted)
- [ ] Public-IP cable unplugged; interface verified no-carrier

## G4 — Updates

- [ ] Stage 1: config backup, update-only, no reboot, VMs keep running
- [ ] Stage 2: planned reboot window, human on site, graceful VM shutdown
- [ ] Worst case (physical console) stated before approval
- [ ] After reboot: kernel, PVE version, firewall, SSH, fail2ban, tailnet,
      web UI, and every VM verified

## G5 — Tailnet and DNS

- [ ] Host joined to tailnet with `accept-dns=false`
- [ ] Key expiry disabled for the host
- [ ] Host DNS points at internal domain controllers
- [ ] Internal short names still resolve as expected

## G6 — Certificates and backup

- [ ] HTTPS certificate for web UI under tailnet name
- [ ] Monthly renewal timer installed and listed
- [ ] VM backup schedule per guest, with retention; restore tested

## G7 — Final verification

- [ ] Web UI by tailnet name: no warning, TOTP prompt
- [ ] Key SSH to the host from the admin seat
- [ ] VM inventory matches expectations
- [ ] Final-state documentation written and stored
