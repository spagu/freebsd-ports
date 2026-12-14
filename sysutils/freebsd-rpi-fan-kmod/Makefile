PORTNAME=	freebsd-rpi-fan-kmod
DISTVERSION=	1.0.0
CATEGORIES=	sysutils

MAINTAINER=	spagu@users.noreply.github.com
COMMENT=	Fan driver (rp1fan) for the Raspberry Pi 5
WWW=		https://github.com/spagu/freebsd-rpi-drivers/tree/main/drivers/fan

LICENSE=	BSD2CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

ONLY_FOR_ARCHS=	aarch64
ONLY_FOR_ARCHS_REASON=	the fan output is on the Raspberry Pi 5 (arm64)

USES=		kmod

USE_GITHUB=	yes
GH_ACCOUNT=	spagu
GH_PROJECT=	freebsd-rpi-drivers
GH_TAGNAME=	v1.0.0
WRKSRC_SUBDIR=	drivers/fan

ALL_TARGET=	module

do-install:
	${INSTALL_KLD} ${WRKSRC}/driver/rp1fan.ko ${STAGEDIR}${KMODDIR}/

.include <bsd.port.mk>
