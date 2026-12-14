PORTNAME=	freebsd-rpi-bt-kmod
DISTVERSION=	1.0.0
PORTREVISION=	1
CATEGORIES=	net

MAINTAINER=	spagu@users.noreply.github.com
COMMENT=	Bluetooth drivers, tools and rc script for Raspberry Pi boards
WWW=		https://github.com/spagu/freebsd-rpi-drivers/tree/main/drivers/bluetooth

LICENSE=	BSD2CLAUSE CYPRESS
LICENSE_COMB=	multi
LICENSE_NAME_CYPRESS=	Cypress firmware licence
LICENSE_FILE_BSD2CLAUSE=	${WRKSRC}/LICENSE
LICENSE_FILE_CYPRESS=	${WRKSRC}/firmware/LICENCE.cypress
LICENSE_PERMS_CYPRESS=	dist-mirror no-dist-sell pkg-mirror no-pkg-sell auto-accept

ONLY_FOR_ARCHS=	aarch64
ONLY_FOR_ARCHS_REASON=	the radios sit on Raspberry Pi boards (arm64)

USES=		kmod

USE_GITHUB=	yes
GH_ACCOUNT=	spagu
GH_PROJECT=	freebsd-rpi-drivers
GH_TAGNAME=	v1.0.0
WRKSRC_SUBDIR=	drivers/bluetooth

# The diagnostic modules rpibtmu and rpibtuart are not built: they are
# test tools, not part of the driver.  "tools" builds the five programs.
ALL_TARGET=	module module-pi5 tools
# The top Makefile runs "cd driver && make" and then a second "cd" on the next
# line; under make -j one shell runs the whole recipe, so the second cd misses.
MAKE_JOBS_UNSAFE=	yes

# The patch files are in the source archive (firmware/, checked against
# tools/firmware.list by the project), so they are no extra distfiles.
FWDIR=		${PREFIX}/share/rpibt/firmware
FW_FILES=	BCM43430B0.hcd BCM43430A1.hcd BCM4345C0.hcd

# Programs of tools/, the start script, and the manual pages of what is
# installed (the pages of rpibtmu and rpibtuart are left out with the modules).
TOOLS=		rpibtprobe rpibtfw rpibtpower rpibtattach rpibtatt
MAN4=		ng_h4.4 rpi5bt.4 rpibtaux.4
MAN8=		rpibt.8 rpibtatt.8 rpibtattach.8 rpibtfw.8 rpibtpower.8 rpibtprobe.8

do-install:
	${INSTALL_KLD} ${WRKSRC}/driver/ng_h4.ko \
		${WRKSRC}/driver/rpibtaux/rpibtaux.ko \
		${WRKSRC}/driver/rpi5bt/rpi5bt.ko ${STAGEDIR}${KMODDIR}/
	${MKDIR} ${STAGEDIR}${PREFIX}/sbin ${STAGEDIR}${PREFIX}/etc/rc.d \
		${STAGEDIR}${PREFIX}/share/man/man4 ${STAGEDIR}${PREFIX}/share/man/man8
	${INSTALL_PROGRAM} ${TOOLS:S|^|${WRKSRC}/tools/|} ${STAGEDIR}${PREFIX}/sbin/
	${INSTALL_SCRIPT} ${WRKSRC}/rc.d/rpibt ${STAGEDIR}${PREFIX}/etc/rc.d/rpibt
	${INSTALL_MAN} ${MAN4:S|^|${WRKSRC}/man/|} ${STAGEDIR}${PREFIX}/share/man/man4/
	${INSTALL_MAN} ${MAN8:S|^|${WRKSRC}/man/|} ${STAGEDIR}${PREFIX}/share/man/man8/
	${MKDIR} ${STAGEDIR}${FWDIR}
	${INSTALL_DATA} ${FW_FILES:S|^|${WRKSRC}/firmware/broadcom/|} \
		${STAGEDIR}${FWDIR}/

.include <bsd.port.mk>
