<h1 align="center">freebsd-ports</h1>

<p align="center">FreeBSD ports for the freebsd-rpi drivers and two laptop drivers, kept as an overlay next to the official ports tree.</p>

<p align="center">
  <img alt="FreeBSD 15" src="https://img.shields.io/badge/FreeBSD-15-AB2B28?style=flat-square&labelColor=1f2328&logo=freebsd&logoColor=white">
  <img alt="Architectures: aarch64, amd64" src="https://img.shields.io/badge/arch-aarch64%20%C2%B7%20amd64-6E7781?style=flat-square&labelColor=1f2328">
  <img alt="Ports: 8" src="https://img.shields.io/badge/ports-8-6E7781?style=flat-square&labelColor=1f2328">
  <img alt="Licence BSD-2-Clause" src="https://img.shields.io/badge/licence-BSD--2--Clause-6E7781?style=flat-square&labelColor=1f2328">
</p>

Each directory here is one port, laid out as in the FreeBSD ports tree: `<category>/<port>/` with a `Makefile`, `distinfo`, `pkg-descr` and `pkg-plist`. A port fetches the source of its driver from that driver's own repository, at the tag or commit named in the `Makefile`. Nothing is built here; this repository only describes how to build.

The ports are not in the official tree yet. Until they are, use this repository as an overlay, or install the packages built from it.

## Ports

| Port | Version | For | Source |
| --- | --- | --- | --- |
| `net/freebsd-rpi-wifi-kmod` | 0.22.20 | Raspberry Pi (aarch64) | [freebsd-rpi-wifi](https://github.com/spagu/freebsd-rpi-wifi) |
| `net/freebsd-rpi-bt-kmod` | 0.0.20261211 | Raspberry Pi (aarch64) | [freebsd-rpi-bt](https://github.com/spagu/freebsd-rpi-bt) |
| `audio/freebsd-rpi-audio-kmod` | 0.0.20261211 | Raspberry Pi (aarch64) | [freebsd-rpi-audio](https://github.com/spagu/freebsd-rpi-audio) |
| `sysutils/freebsd-rpi-soc-kmod` | 0.1.0 | Raspberry Pi 3 and 4 (aarch64) | [freebsd-rpi-soc](https://github.com/spagu/freebsd-rpi-soc) |
| `sysutils/freebsd-rpi-rp1-kmod` | 0.2.0 | Raspberry Pi 5 (aarch64) | [freebsd-rpi-rp1](https://github.com/spagu/freebsd-rpi-rp1) |
| `audio/acpi_intel_sst-kmod` | 0.69.3 | Dell XPS 13 9343 laptop (amd64) | [acpi_intel_sst](https://github.com/spagu/acpi_intel_sst) |
| `audio/sst-panel` | 0.69.3 | the same laptop | [acpi_intel_sst](https://github.com/spagu/acpi_intel_sst) |
| `sysutils/intel_rapl-kmod` | 0.2.0 | Intel laptops (amd64) | [intel_rapl](https://github.com/spagu/intel_rapl) |

A kernel module is bound to the kernel it was built against, so build the `-kmod` ports on the FreeBSD release you run, with its kernel sources in `/usr/src`.

## Use it as an overlay

You need the official ports tree in `/usr/ports` and the kernel sources in `/usr/src`.

```sh
git clone https://github.com/spagu/freebsd-ports /usr/local/ports-overlay
echo 'OVERLAYS=/usr/local/ports-overlay' >> /etc/make.conf
make -C /usr/local/ports-overlay/net/freebsd-rpi-wifi-kmod install clean
```

With poudriere, add the repository as a second ports tree and name it with `-O` when you build:

```sh
poudriere ports -c -p overlay -m git -U https://github.com/spagu/freebsd-ports
poudriere bulk -j 151arm64 -p default -O overlay net/freebsd-rpi-wifi-kmod
```

## Install the packages instead

The Raspberry Pi packages are built from these ports and published, signed, at https://freebsd.tradik.com/m/ports/. That page has the `pkg` repository settings and the public key. The images of [freebsd-rpi](https://github.com/spagu/freebsd-rpi) come with that repository set up.

## Updating a port

1. Tag the driver in its own repository (`v1.2.3`). A driver without tags is pinned to a full commit id.
2. In a checkout of [freebsd-rpi](https://github.com/spagu/freebsd-rpi), run `scripts/update-port.sh -C <this checkout> -p <category>/<port> v1.2.3`. It rewrites `DISTVERSION`, `GH_TAGNAME` and `distinfo`.
3. Commit here, add a line to [CHANGELOG.md](CHANGELOG.md), push.
4. In freebsd-rpi, point `portsCommit` of `scripts/ports.conf` at the new commit. The package build takes the ports from exactly that commit.

Before a port goes to the official tree it still has to pass `portlint -AC` and `poudriere testport`; neither has been run yet.

## Status

The five Raspberry Pi ports were built into packages on FreeBSD 15.1 (aarch64) on 2026-12-12, and one of those packages was installed with `pkg` in a virtual machine. They have not been tried on a board from these packages yet. The three laptop ports have not been built from this repository.

## Licence

The port files are under the BSD 2-Clause licence, see [LICENSE](LICENSE). Each driver has its own licence, named in its port's `Makefile`; the Wi-Fi and Bluetooth ports also install firmware files under the vendors' licences.
