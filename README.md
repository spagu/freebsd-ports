<h1 align="center">freebsd-ports</h1>

<p align="center">FreeBSD ports for drivers that are not in the official ports tree yet, kept as an overlay next to it.</p>

<p align="center">
  <img alt="FreeBSD ports overlay" src="https://img.shields.io/badge/FreeBSD-ports%20overlay-AB2B28?style=flat-square&labelColor=1f2328&logo=freebsd&logoColor=white">
  <img alt="Licence BSD-2-Clause" src="https://img.shields.io/badge/licence-BSD--2--Clause-6E7781?style=flat-square&labelColor=1f2328">
</p>

This repository is laid out as the FreeBSD ports tree is: `<category>/<port>/`, each with a `Makefile`, `distinfo`, `pkg-descr` and `pkg-plist`. Nothing is built here; a port only describes how to build.

Each port speaks for itself:

- `pkg-descr` says what the port is and which hardware it is for.
- The `Makefile` names the version (`DISTVERSION`), the source repository and the tag or commit to fetch, the licence, and the architectures if the port is limited to some.
- `distinfo` holds the checksum of that source.

To see which ports exist, list the category directories. What changed and when is in [CHANGELOG.md](CHANGELOG.md).

A kernel module is bound to the kernel it was built against, so build the `-kmod` ports on the FreeBSD release you run, with its kernel sources in `/usr/src`.

## Use it as an overlay

You need the official ports tree in `/usr/ports` and the kernel sources in `/usr/src`.

```sh
git clone https://github.com/spagu/freebsd-ports /usr/local/ports-overlay
echo 'OVERLAYS=/usr/local/ports-overlay' >> /etc/make.conf
make -C /usr/local/ports-overlay/<category>/<port> install clean
```

With poudriere, add the repository as a second ports tree and name it with `-O` when you build:

```sh
poudriere ports -c -p overlay -m git -U https://github.com/spagu/freebsd-ports
poudriere bulk -j <jail> -p default -O overlay <category>/<port>
```

## Install the packages instead

Packages built from these ports are published, signed, at https://freebsd.tradik.com/m/ports/. That page has the `pkg` repository settings and the public key. The images of [freebsd-rpi-images](https://github.com/spagu/freebsd-rpi-images) come with that repository set up.

## Updating a port

1. Tag the driver in its own repository (`v<version>`). A driver without tags is pinned to a full commit id.
2. In a checkout of [freebsd-rpi-images](https://github.com/spagu/freebsd-rpi-images), run `scripts/update-port.sh -C <this checkout> -p <category>/<port> v<version>`. It rewrites `DISTVERSION`, `GH_TAGNAME` and `distinfo`.
3. Commit here, add a line to [CHANGELOG.md](CHANGELOG.md), push.
4. In freebsd-rpi-images, point `portsCommit` of `scripts/ports.conf` at the new commit. The package build takes the ports from exactly that commit.

Before a port goes to the official tree it has to pass `portlint -AC` and `poudriere testport`. What has been built and tested so far is recorded in [CHANGELOG.md](CHANGELOG.md).

## Licence

The port files are under the BSD 2-Clause licence, see [LICENSE](LICENSE). Each driver has its own licence, named in its port's `Makefile`; some ports also install firmware files under the vendors' licences.
