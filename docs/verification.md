# Verification

Every group ended with checks from the administrator's seat and, where it
mattered, from outside. "Installed" was never accepted as "working".

## Per-group checks

| Group | Verified how |
| --- | --- |
| G0 | Audit output reviewed per host; login history searched for successful external logins; account list compared with expectations |
| G1 | SSH + web UI reachable from LAN seat; ports silent from an external vantage; VMs still running; public bridge down after config change |
| G2 | Fresh key login in a new session before passwords were disabled; password login refused afterwards; fail2ban ban triggered by test failures and then unbanned |
| G3 | Password change timestamps confirmed; logout/login with TOTP for root and admin web accounts; disabled account cannot log in; public interface shows no carrier after cable unplug; legacy firewall unreachable after power-off |
| G4 stage 1 | Package versions before/after; running kernel unchanged; VM PIDs unchanged; firewall/SSH/fail2ban/tailnet/web UI re-checked |
| G4 stage 2 | New kernel running; PVE version; firewall rules present; public interface still down; SSH/fail2ban/tailnet/web UI working; each VM in its expected state |
| G5 | Tailnet status connected; key expiry shown as disabled; internal short names still resolve via LAN DNS; host DNS points at internal controllers |
| G6 | Web UI by tailnet name loads with a valid certificate and no warning; renewal timer listed and scheduled; first VM backups complete and a restore test guest boots |
| G7 | Seat verification end to end: web UI + TOTP, key SSH to all hosts, VM inventory |

## Ongoing

- Login attempts are reviewed when something looks odd; a silent host is
  the expected state, so noise stands out.
- Certificate renewal runs monthly by timer; a failed renewal would show
  up as a browser warning on the tailnet name, which is itself a signal.
- New VMs get a backup schedule as part of creation, not as an afterthought.
