---
name: server-kernel-updates
description: "Prod kernel updates install but nobody reboots; CVE-2026-98432 fixed (kernel 5.15.0-204 since 2026-11-20), old nftables/MPTCP mitigation still on"
metadata:
  node_type: memory
  type: project
  originSessionId: 7b120d03-8b60-46bd-8f79-6944ae0198e6
  modified: 2026-11-20T12:29:09.157Z
---

`ubuntu-blackpony` (Ubuntu 22.04) installs kernel updates but nobody reboots
unless asked: on 2026-10-30 it was still on a kernel from early 2025, and on
2026-11-20 `/var/run/reboot-required` was there again.

History:
- 2026-10-30: `apt full-upgrade` + `reboot` to 5.15.0-202. CVE-2026-98432
  (IPv4 TCP use-after-free, remote) had no Ubuntu fix yet, so a temporary
  mitigation went on: nftables table `ip ipopts` dropping TCP packets with
  IPv4 options (`/etc/ipopts.nft`, loaded at boot by `/etc/cron.d/ipopts`,
  `@reboot root /usr/sbin/nft -f /etc/ipopts.nft`, separate from ufw) and
  MPTCP off (`/etc/sysctl.d/99-no-mptcp.conf`, `net.mptcp.enabled = 0`).
- 2026-11-20: NGINX2Root (CVE-2026-123007 and others). nginx updated to
  `1.18.0-6ubuntu14.24` (fixed from 14.23, USN-9159-1); HTTP/2 is not
  enabled on this server. Then `apt full-upgrade` + `reboot`: running
  5.15.0-204.214 (fixed for CVE-2026-98432 from 5.15.0-203). nginx,
  php8.5-fpm and mariadb came back active.

**Why:** the CVE-2026-98432 mitigation is no longer needed but was left in
place; it can be removed (`nft delete table ip ipopts`, delete the two
files) whenever Raquel wants.

**How to apply:** when security work comes up, check
`cat /proc/version_signature` and `ls /var/run/reboot-required` first, and
compare Ubuntu package versions with `dpkg -l` (Ubuntu backports keep the
upstream number: nginx stays 1.18.0). Commands one per line, see
[[server-file-ownership]].
