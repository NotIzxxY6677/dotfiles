# dotfiles

Personal post-install configs and reference notes for a privacy-hardened Linux (Fedora KDE) and Windows setup: encrypted DNS, authenticated time sync, and reduced telemetry.

Everything here is a drop-in file or a reference document, not an installer — nothing runs itself. Copy what you want to the destinations below.

## What's included

- **`common/`** — cross-platform references: a partial `dnscrypt-proxy.toml` (overrides only) and a list of privacy-focused DNS/NTP servers.
- **`linux/`** — Fedora KDE post-install notes, plus `networking/` drop-ins for DNS and transport tuning:
  - `encrypted-dns/` and `proxy-dns/` are two **alternative** encrypted-DNS stacks — deploy one, not both. Under `encrypted-dns/`, systemd-resolved speaks DNS-over-TLS directly to public resolvers; under `proxy-dns/`, it forwards to a local `dnscrypt-proxy` instead.
  - `90-disable-nm-dns.conf` takes NetworkManager out of the DNS path.
  - `99-net-transport-optimization.conf` is a heavily annotated sysctl drop-in (BBR/fq, ECN, MTU blackhole recovery, buffer ceilings).
  - `nts/` and `unencrypted-ntp/` are two **alternative** chrony configs — deploy one, not both. `nts/` is NTS-only (authenticated) and non-smearing; `unencrypted-ntp/` is plain, unauthenticated NTP against Google and Amazon, which hide leap seconds behind a shared 24-hour linear smear (12:00 UTC → 12:00 UTC).
  - Each DNS variant ships a `time-sync-rescue.md` runbook for the cold-boot DNS/clock deadlock (see Notes).
  - `10-rates.conf` (directly under `linux/`) is a PipeWire drop-in that sets the default and allowed sample rates.
- **`windows/`** — Group Policy privacy hardening checklist, `winget` app lists, a UTC-RTC registry tweak, a disk-partitioning script, and misc hardware/app config notes.

## Installation

There's no single install script; apply the pieces you want by hand.

**Linux drop-ins** (pick one of `encrypted-dns/` or `proxy-dns/` for the DNS line, and one of `nts/` or `unencrypted-ntp/` for the time line):

```bash
sudo cp linux/networking/90-disable-nm-dns.conf /etc/NetworkManager/conf.d/
sudo cp linux/networking/99-net-transport-optimization.conf /etc/sysctl.d/
sudo cp linux/networking/encrypted-dns/90-dns-strict-policy.conf /etc/systemd/resolved.conf.d/
# or: sudo cp linux/networking/proxy-dns/90-dns-bridge-policy.conf /etc/systemd/resolved.conf.d/

sudo cp linux/networking/nts/chrony.conf /etc/chrony.conf
sudo cp linux/networking/nts/chronyd /etc/sysconfig/chronyd
# or: sudo cp linux/networking/unencrypted-ntp/chrony.conf /etc/chrony.conf
#     sudo cp linux/networking/unencrypted-ntp/chronyd /etc/sysconfig/chronyd

sudo systemctl restart NetworkManager systemd-resolved chronyd
sudo systemctl restart systemd-sysctl   # same parser and precedence as boot
sudo dracut --regenerate-all --force    # every initramfs carries a copy of the sysctl file

# Optional: PipeWire sample rates (restart PipeWire as your normal user, not root)
sudo mkdir -p /etc/pipewire/pipewire.conf.d
sudo cp linux/10-rates.conf /etc/pipewire/pipewire.conf.d/
systemctl --user restart pipewire
```

If you're using `proxy-dns/`, also merge `common/dnscrypt-proxy-reference.txt` into `/etc/dnscrypt-proxy/dnscrypt-proxy.toml` (it's overrides only, not a complete config).

**Windows:**

```bat
:: Run as Administrator; edit the disk number inside the script first
windows\setup-partitions.bat

:: Import the UTC RTC tweak
reg import windows\enable-utc.reg
```

Then run the `winget install` commands in `windows/apps.txt` (or `apps-for-others.txt`) one at a time, and work through `windows/windows-group-policy-settings.md` manually in `gpedit.msc` — Group Policy isn't scriptable from a plain file.

## Requirements

- Linux side: systemd-resolved and NetworkManager (Fedora KDE defaults); `dnscrypt-proxy` only if using the `proxy-dns/` variant; chrony 4.6+ for the `nts/` variant, 4.0+ for `unencrypted-ntp/`.
- Windows side: `winget`; Pro/Enterprise/Education edition for `gpedit.msc`.

## Notes

- `dns=none` (in `90-disable-nm-dns.conf`) means nothing writes `/etc/resolv.conf` — point it at the stub yourself (symlink to `/run/systemd/resolve/stub-resolv.conf`) or name resolution stops at the next reboot.
- Both DNS stacks depend on a correct clock for TLS, and time sync depends on DNS — a circular dependency covered by the `time-sync-rescue.md` runbooks and by `chronyd -s`, which floors the clock at boot from the drift file.
- `tuned` starts after `systemd-sysctl`, but it re-applies `/etc/sysctl.d` on top of its own profile (`reapply_sysctl = 1`), so it cannot override `99-net-transport-optimization.conf` except for the two `-`-prefixed keys, and only through a profile that sets them. The real override risk is `/etc/sysctl.conf`, which sorts after this file; keep it comment-only. `default_qdisc = fq` reaches existing interfaces only after a reboot. See ORDERING and VERIFY in the file.

## Licensing

`windows/windows-group-policy-settings.md` is a derivative of the [Privacy Guides Group Policy Settings guide](https://www.privacyguides.org/en/os/windows/group-policies/), licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) per the attribution header in that file. Everything else in this repo has no separate license file.
