PORTNAME=	freshsource
PORTVERSION=	1.0.0
PORTREVISION=	4
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMESUFFIX=	-www-dependencies
DISTFILES=	# none
EXTRACT_ONLY=	# none

MAINTAINER=	dan@langille.org
COMMENT=	For use by Dan Langille only
WWW=		https://github.com/FreshPorts/freshsource

# For FreshSource dev instances: the website is a git checkout in ${WWWDIR}
# and this port supplies only the symlinks into FreshPorts and ${ETCDIR}.
RUN_DEPENDS=	freshports-www-dependencies>0:freshports/freshports-www-dependencies

CONFLICTS_INSTALL=	freshsource-www

NO_BUILD=	YES
NO_ARCH=	YES

# FP_WWWDIR and FP_LINKS, shared with freshsource-www
.include "${.CURDIR}/../freshsource-www/Makefile.links"

do-install:
	${MKDIR} ${STAGEDIR}${WWWDIR}/configuration
	${MKDIR} ${STAGEDIR}${WWWDIR}/include
	${MKDIR} ${STAGEDIR}${WWWDIR}/www/images

	${LN} -sf ${ETCDIR}/database.php ${STAGEDIR}${WWWDIR}/configuration

# symlinks into FreshPorts
.for _link in ${FP_LINKS}
	${LN} -sf ${FP_WWWDIR}/${_link} ${STAGEDIR}${WWWDIR}/${_link:H}
.endfor

.include <bsd.port.mk>
