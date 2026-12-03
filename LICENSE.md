# Licence

What you may do with this repository's code, and what the parts of it that are not Liminal's ask of you.

## This repository's code

Everything in this repository that Liminal's authors wrote (its code, tests, test data and documents: all of it but
what the next section names) is under the BSD Zero Clause License (0BSD, SPDX `0BSD`). Its full text is in
[LICENSE](LICENSE). In short: you may use, copy, change and pass it on for any purpose, with or without a fee, with no
conditions at all, not even keeping a notice. It comes with no warranty of any kind.

The copyright holder may release future versions under a stricter licence. Every version already released stays under
0BSD for good: what you have under 0BSD, you keep under 0BSD. Contributions from outside are accepted only under 0BSD,
on terms that keep that freedom for the holder.

## Third-party parts in this repository

None. The files in `tests/recorded` are virsh outputs in the shape virsh prints them, recorded or written for the tests
(names and numbers only); they are Liminal's, under 0BSD.

The plugin names its icon (`libvirt`, libvirt's tin); the drawing is in liminal-libs' `icons.js`, not here, and
liminal-libs' LICENSE.md says what applies to makers' marks drawn as icons (each maker's trademark rules: a mark names
the product and implies no endorsement).

## Dependencies (installed, not included)

What pip installs with this package. None of it is in this repository.

- **liminal-libs** (`>=1.49.0`, pcxmac-dev/liminal-libs): Liminal's own library, under 0BSD (decision D21). Its own
  dependencies and their licences are listed in its LICENSE.md.

For the tests only (the `dev` extra, never installed with the plugin): pytest (MIT). The CI workflow
(`.github/workflows/ci.yml`) runs on GitHub with GitHub's `actions/checkout` and `actions/setup-python` (both MIT):
build-time only, never shipped.

All of these are notice-only at most: whoever redistributes one of them keeps its licence and copyright notices with it.
None asks more than that.

## Software and services it drives

- **libvirt** (`virsh` and its daemons: `libvirtd`, or `virtqemud`, `virtnetworkd` and `virtstoraged`, with `virtlogd`,
  `virtlockd` and `libvirt-guests`): LGPL-2.1-or-later. Run as the `virsh` command in the C locale; no libvirt library
  is imported into Liminal.
- **QEMU/KVM**, which libvirt runs: QEMU GPL-2.0 (general knowledge, to confirm); KVM is part of the Linux kernel
  (GPL-2.0).
- **Your distribution's own tools**: systemd's `systemctl` or OpenRC's and the SysV scripts (to read and start libvirt's
  services), and `sudo -n` (root without a password, never asked for one). They come under your distribution's licences.
- The plugin installs none of these: it only names your distribution's command (apt, dnf, emerge...).

None of this is in this repository or shipped by Liminal. You install each program (or the plugin installs it on your
click, from its maker's own servers) and you accept its licence or terms yourself. Liminal runs it as a separate program
and talks to it over its command line, its API or its files, so its licence places no condition on Liminal's code.
Conditions would apply only to whoever passes that software itself on to others, for example in an installer or a disk
image.

Liminal's master licence summary: https://github.com/pcxmac-dev/liminal/blob/main/LICENSES.md
