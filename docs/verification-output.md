# Verification output (examples)

Illustrative, sanitized excerpts of the kind of output checked after each
group. Addresses and names are placeholders.

## Firewall posture (G1)

```
$ pve-firewall status
Status: enabled/running

# input policy DROP; rules allow 22 and 8006 from <lan-subnet> and the
# tailnet range only. From outside, both ports time out (no reply).
```

## Public interface after cable unplug (G3)

```
$ ip link show <public-iface>
<public-iface>: <BROADCAST,MULTICAST> mtu 1500 state DOWN
$ cat /sys/class/net/<public-iface>/carrier
0
```

Carrier `0` is the point: the exposure is gone at the physical layer, not
merely filtered.

## SSH authentication (G2)

```
$ ssh -o PreferredAuthentications=password admin@<host>
admin@<host>: Permission denied (publickey).

$ ssh admin@<host> 'hostname; whoami'
<host>
admin
```

## fail2ban (G2)

```
$ fail2ban-client status sshd
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
|  `- Total failed:     <n>
`- Actions
   |- Currently banned: 1     <- test address, during the ban test
   `- Total banned:     <n>
```

After the test the address was unbanned and `Currently banned` returned
to `0`.

## After staged update + planned reboot (G4)

```
$ uname -r
<new-kernel-version>
$ pveversion
pve-manager/<new-version> (running kernel: <new-kernel-version>)
$ qm list
      VMID NAME                 STATUS
       100 <guest-a>            running
       102 <guest-b>            running
       101 <guest-c>            stopped   <- expected; kept off deliberately
```

## Tailnet and certificate (G5–G6)

```
$ tailscale status
<tailnet-address>  <host>  <os>  -
# key expiry: disabled for this machine

$ systemctl list-timers | grep cert
<next-run>  <left>  <last-run>  <ago>  cert-renew.timer  cert-renew.service
```

Opening `https://<host>.<tailnet-name>:8006` shows a valid certificate and
the TOTP prompt; opening the same UI by LAN address still warns, because
the certificate names the tailnet hostname. That difference is expected.
