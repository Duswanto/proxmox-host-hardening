# Hardening plan

Rules that applied to every group, on every host:

- **Audit before change.** No group starts from assumptions.
- **Exact-scope approval.** Each group names the services it touches, the
  expected downtime (usually none), and how the result will be verified,
  before it runs.
- **Backup first.** Host configuration is backed up (root-only) before the
  group changes anything.
- **Verify from the seat.** After each group, the administrator logs in the
  way they normally would — key SSH, web UI with TOTP — and the outside
  view is checked too.
- **One host at a time.** A host is finished and verified before the next
  one starts, so a mistake never takes the whole fleet.

## Groups

| Group | Scope | Downtime |
| --- | --- | --- |
| G0 | Read-only audit: interfaces, services, accounts, logins, updates, compromise indicators | None |
| G1 | Host firewall: management (22/8006) from LAN + tailnet only, default DROP; unused public bridge/interface down; rpcbind off | None expected; verified from admin seat |
| G2 | SSH key installed and proven, then key-only + `AllowUsers`; fail2ban installed, ban/unban tested | None; key proven before passwords off |
| G3 | Root/admin passwords rotated; TOTP 2FA on web UI with recovery keys; unused admin account disabled; public-IP cable unplugged, no-carrier verified | None |
| G4 | Updates, split: stage 1 update-only (no reboot, VMs keep running); stage 2 planned reboot with graceful VM shutdown | Stage 2: planned window; worst case physical console |
| G5 | Tailnet on all hosts, `accept-dns=false`, key expiry disabled; host DNS to internal domain controllers | None |
| G6 | HTTPS certificates for web UI under tailnet names + monthly renewal timer; VM backup schedules per new VM | None |
| G7 | Final seat verification (web UI no warning + TOTP, key SSH) and final documentation | None |

## Why this order

Containment (G1) comes before authentication (G2–G3) so the brute force
stops immediately, while the admin still has the LAN path to work from.
Updates (G4) come after access is locked down, and are split so the risky
part — the reboot — happens when a human is physically present. Tailnet and
certificates (G5–G6) then make the secure path also the convenient path,
which is what keeps it in use.
