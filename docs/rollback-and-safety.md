# Rollback and safety

Hardening a hypervisor is changing the locks on the building while people
are inside. The safety rules mattered as much as the settings.

## Before each group

- **Config backup.** Host configuration (network, firewall, SSH, Proxmox
  cluster files) copied to a root-only backup directory on the host, named
  by date and group.
- **Exact scope.** The group states which services it touches, the expected
  downtime, and the verification steps. Approval covers that scope only;
  scope does not grow mid-action.
- **Worst case stated.** For the reboot group: if the host fails to boot,
  recovery needs physical console access and the guests stay down until
  then. That sentence is what moved the reboot to a window with a human
  in the building.

## Lockout prevention

- The SSH key is proven in a fresh session before password login is
  disabled, and the existing session stays open until the new path works.
- Firewall rules are added with the admin's current path allowed first;
  the default DROP comes after the allow rules are verified.
- TOTP is enrolled and tested with a logout/login cycle while recovery
  keys exist and are stored by the owner.
- Unused accounts are disabled, not deleted: reversible, auditable.

## Rollback paths

| Change | Rollback |
| --- | --- |
| Firewall rules | Restore backed-up firewall config; or disable the host firewall from console/LAN |
| SSH settings | Restore backed-up `sshd_config` from console or the still-open session |
| Account disabled | Re-enable the account; passwords are rotated, not shared, so no old credential returns |
| Public interface down / cable unplugged | Reconnect deliberately — but the point is that nobody does this by accident |
| Package update (stage 1) | No reboot yet: the running system is unchanged; the new kernel only takes effect at the planned reboot |
| Reboot into new kernel | Previous kernel remains selectable at the boot menu from the physical console |
| Certificate install | Proxmox keeps the self-signed fallback; remove the custom certificate to revert |

## What is deliberately not done

- No management port forwarding, ever. Remote access is the tailnet.
- No shared admin passwords between hosts; rotation is per host.
- No "temporary" firewall openings without an expiry and a note.
