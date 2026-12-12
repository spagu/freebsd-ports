# Changelog

All notable changes. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- `audio/freebsd-rpi-audio-kmod` 0.3.0: the driver at tag `v0.3.0`; the package now installs four modules (`bcm2835_i2s` and `bcm2835_pwmaudio` added).
- `audio/freebsd-rpi-audio-kmod` 0.0.20261212: the driver at commit `90585fe`, which also builds against FreeBSD 15.2.

### Added

- The eight ports, moved here from the `ports/` directories of the driver repositories as they were at the commits freebsd-rpi pinned on 2026-12-12: `net/freebsd-rpi-wifi-kmod` 0.22.20, `net/freebsd-rpi-bt-kmod` 0.0.20261211, `audio/freebsd-rpi-audio-kmod` 0.0.20261211, `sysutils/freebsd-rpi-soc-kmod` 0.1.0, `sysutils/freebsd-rpi-rp1-kmod` 0.2.0, `audio/acpi_intel_sst-kmod` 0.69.3, `audio/sst-panel` 0.69.3, `sysutils/intel_rapl-kmod` 0.2.0.

### Changed

- README is now general and timeless: no version numbers, dates, port list or build status. Each port describes itself in its `Makefile` and `pkg-descr`; status lives here.

### Status

- 2026-12-12: the five Raspberry Pi ports were built into packages on FreeBSD 15.1 (aarch64), and one of those packages was installed with `pkg` in a virtual machine. Not yet tried on a board from these packages. The three laptop ports have not been built from this repository. `portlint -AC` and `poudriere testport` have not been run on any port.
