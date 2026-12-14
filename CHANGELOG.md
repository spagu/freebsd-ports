# Changelog

All notable changes. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- The five Raspberry Pi ports (`net/freebsd-rpi-wifi-kmod`, `net/freebsd-rpi-bt-kmod`, `audio/freebsd-rpi-audio-kmod`, `sysutils/freebsd-rpi-soc-kmod`, `sysutils/freebsd-rpi-rp1-kmod`) take their source from `spagu/freebsd-rpi-drivers` at tag `v1.0.0` and are version 1.0.0. Each builds its driver folder (`WRKSRC_SUBDIR=drivers/<driver>`); the package names and the files they install are unchanged.
- `audio/freebsd-rpi-audio-kmod` 0.3.0: the driver at tag `v0.3.0`; the package now installs four modules (`bcm2835_i2s` and `bcm2835_pwmaudio` added).
- `audio/freebsd-rpi-audio-kmod` 0.0.20261212: the driver at commit `90585fe`, which also builds against FreeBSD 15.2.

### Added

- `net/freebsd-rpi-bt-kmod` 1.0.0_1: the package installs the programs `rpibtprobe`, `rpibtfw`, `rpibtpower`, `rpibtattach` and `rpibtatt` (`sbin`), the start script `etc/rc.d/rpibt` and the manual pages of the modules and programs. `hccontrol` and the other base tools are not in the package: on a pkgbase system they come from `FreeBSD-bluetooth` and `FreeBSD-bluetooth-lib`.
- `sysutils/freebsd-rpi-fan-kmod` 1.0.0: the `rp1fan` module for the Raspberry Pi 5.
- The eight ports, moved here from the `ports/` directories of the driver repositories as they were at the commits freebsd-rpi pinned on 2026-12-12: `net/freebsd-rpi-wifi-kmod` 0.22.20, `net/freebsd-rpi-bt-kmod` 0.0.20261211, `audio/freebsd-rpi-audio-kmod` 0.0.20261211, `sysutils/freebsd-rpi-soc-kmod` 0.1.0, `sysutils/freebsd-rpi-rp1-kmod` 0.2.0, `audio/acpi_intel_sst-kmod` 0.69.3, `audio/sst-panel` 0.69.3, `sysutils/intel_rapl-kmod` 0.2.0.

### Changed

- README is now general and timeless: no version numbers, dates, port list or build status. Each port describes itself in its `Makefile` and `pkg-descr`; status lives here.

### Status

- 2026-12-12: the five Raspberry Pi ports were built into packages on FreeBSD 15.1 (aarch64), and one of those packages was installed with `pkg` in a virtual machine. Not yet tried on a board from these packages. The three laptop ports have not been built from this repository. `portlint -AC` and `poudriere testport` have not been run on any port.
