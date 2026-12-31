# Security policy

This repository is a sanitized portfolio case study. It contains no
production configuration, credentials, addresses, or host names — only
documentation and placeholder examples.

If you spot something in this repository that looks like a real credential,
address, or internal identifier, please open an issue (without quoting the
value) so it can be removed and rotated.

General notes for anyone reusing the checklist:

- Never expose a hypervisor management interface to the internet; use a
  private overlay network or a jump host.
- Prove key-based SSH login from your own seat before disabling password
  login, and keep a console path available while you change access rules.
- Back up host configuration before every change group, and state the worst
  case (including physical console access) before approving a reboot.
