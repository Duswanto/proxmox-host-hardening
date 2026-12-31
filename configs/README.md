# Configuration examples

Sanitized examples with placeholder values only. Adapt the placeholders
(`<lan-subnet>`, `<tailnet-range>`, `<host>`, `<admin-user>`) to your
environment; never commit real addresses, host names, or keys.

| File | What it shows |
| --- | --- |
| `pve-firewall-rules.example` | Host firewall: management from LAN + tailnet, default DROP |
| `sshd-hardening.conf.example` | Key-only SSH with an allow-list |
| `fail2ban-jail.local.example` | fail2ban SSH jail |
| `cert-renew.timer.example` | Monthly certificate renewal timer for the web UI |
