PORTNAME=	freebsd-rpi-rp1-kmod
DISTVERSION=	1.0.0
CATEGORIES=	sysutils

MAINTAINER=	spagu@users.noreply.github.com
COMMENT=	Drivers for the RP1 I/O chip of the Raspberry Pi 5 (GPIO, PWM, Ethernet, UART, I2C, SPI)
WWW=		https://github.com/spagu/freebsd-rpi-drivers/tree/main/drivers/rp1

LICENSE=	BSD2CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

ONLY_FOR_ARCHS=	aarch64
ONLY_FOR_ARCHS_REASON=	the drivers are for Raspberry Pi boards (arm64)

USES=		kmod

USE_GITHUB=	yes
GH_ACCOUNT=	spagu
GH_PROJECT=	freebsd-rpi-drivers
GH_TAGNAME=	v1.0.0
WRKSRC_SUBDIR=	drivers/rp1

ALL_TARGET=	modules
KMODS=		rp1 rp1gpio rp1pwm rp1eth rp1uart rp1iic rp1spi

do-install:
	@for m in ${KMODS}; do \
		${INSTALL_KLD} ${WRKSRC}/driver/$$m/$$m.ko ${STAGEDIR}${KMODDIR}/ || exit 1; \
	done

.include <bsd.port.mk>
