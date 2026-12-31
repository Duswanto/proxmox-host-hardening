# Lessons learned

1. **"Decommissioned" is not the same as "off".** The scariest finding —
   attack traffic apparently coming from inside the LAN — was a legacy
   firewall that had been retired on paper but was still powered on and
   NAT-ing internet probes. Verify decommissioning at the power cable, and
   when traffic looks impossible, question the topology before the people.

2. **Remove exposure physically, not just logically.** A firewall rule can
   be edited by the next admin; an unplugged cable with a verified
   no-carrier state cannot be undone by accident. Use both layers.

3. **Prove the new key before disabling the old door.** Every lockout story
   starts with changing authentication from the only session that works.
   Fresh-session proof first, then disable passwords.

4. **Split updates from reboots.** Update-only first, while guests keep
   running; reboot later, planned, with a human present. The worst case
   ("this may need a physical console") belongs in the approval request,
   not in the incident report.

5. **Installed is not verified.** fail2ban was only trusted after a real
   ban/unban cycle; TOTP after a real logout/login; the firewall after an
   outside check. Each control demonstrated, not assumed.

6. **One standard, host by host.** Reusing the same group definitions on
   all four hosts turned a pile of individual fixes into a posture that can
   be described, audited, and repeated on the next host in an afternoon.

7. **Make the secure path the convenient path.** Tailnet access plus a
   valid certificate under the tailnet name means the safe way in is also
   the pleasant way in — no warning click-throughs training people to
   ignore browser warnings.

8. **Disable, don't delete.** The unused admin account was disabled, so
   the change is reversible and visible in an audit. Deletion would have
   destroyed the evidence that it ever existed.

9. **Servers must not expire off the management network.** Disabling
   tailnet key expiry for hosts (with ACLs and key-only SSH still in
   force) prevents the 2 a.m. surprise of a host that quietly left.
