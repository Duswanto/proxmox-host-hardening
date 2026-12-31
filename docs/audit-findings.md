# Audit findings (G0, read-only)

The audit changed nothing. Each host was inventoried over SSH from the admin
seat: interfaces and addresses, listening services, local and Proxmox
accounts, login history, package update state, firewall state, and basic
compromise indicators (unknown accounts, unexpected cron entries, modified
system binaries timestamps, outbound connections).

## Fleet

Four Proxmox VE hosts on the office LAN, renamed here host-a to host-d,
running PVE 8.4 and 9.3. They carry the office's virtual machines; the hosts
themselves are the crown jewels, so they were hardened before anything
running on them was changed.

## Findings

| # | Finding | Risk |
| --- | --- | --- |
| 1 | Some hosts had a second interface with a public address; SSH and the web UI answered from the internet | Constant brute force against the hypervisor itself |
| 2 | SSH password login enabled, no allow-list | One guessed/leaked password = every VM |
| 3 | No host firewall policy (or a permissive one) | Every listening service reachable wherever the host is |
| 4 | No two-factor authentication on the web UI | Password-only root access to the hypervisor |
| 5 | Unused admin accounts still enabled | Extra credential surface nobody watches |
| 6 | rpcbind and other unneeded services listening | Unnecessary attack surface |
| 7 | Package updates behind, including kernel | Known-vulnerability window |
| 8 | No tailnet presence on some hosts; DNS not consistently internal | Management depended on the exposed paths |
| 9 | Apparent attack traffic sourced from a LAN address | Unknown internal actor — or a misread of the topology |

## The good news

- No malware, backdoor, or unknown account was found on any host.
- Login history showed no successful internet login; the brute force was
  noise, not (as far as the logs show) a breach.
- Finding 9 was later root-caused: a decommissioned legacy firewall was
  still powered on and NAT-ing internet probes, so they appeared to come
  from its LAN address. It was powered off and verified unreachable.

## Decision

Harden in place, host by host, in approved groups with a config backup
before each group — rather than reinstalling, which would have meant long
downtime for every guest. Order: the busiest host first, then the rest,
reusing the same group definitions so the result is one standard, not four
snowflakes.
