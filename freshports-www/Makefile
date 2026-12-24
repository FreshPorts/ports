PORTNAME=	freshports
DISTVERSION=	2.16.53
PORTREVISION=	0
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMESUFFIX=	-www

MAINTAINER=	dan@langille.org
COMMENT=	For use by Dan Langille only
WWW=		https://github.com/FreshPorts/freshports

LICENSE=	BSD2CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

USE_GITHUB=	yes
GH_ACCOUNT=	FreshPorts

NO_BUILD=	YES

SUB_FILES=	freshports-www.conf.newsyslog freshports-www.conf.syslog \
		php.conf.newsyslog

# USES, USERS, RUN_DEPENDS, CONF_FILES and so on, shared with freshports-www-dependencies
.include "${.CURDIR}/Makefile.depends"

# only this port has this one
CONF_FILES+=	vhosts.conf.nginx

.include <bsd.port.pre.mk>

do-install:
	@${ECHO} "Installing in ${WWWDIR}"
	${MKDIR} ${STAGEDIR}${WWWDIR}

# we don't need this in here.
	${RM} -rf ${WRKSRC}/docs

# install everything +x, because it's easier
# .gitignore files are for git checkouts only
	@(cd ${WRKSRC} && ${COPYTREE_BIN} . ${STAGEDIR}${WWWDIR} "! -name .gitignore")

# shown in the page source by freshports_PackageVersionComment()
	${ECHO_CMD} ${PKGVERSION} > ${STAGEDIR}${WWWDIR}/VERSION

# move configuration files to the right place
	${MKDIR} ${STAGEDIR}${ETCDIR}
.for _conf in ${CONF_FILES}
	${INSTALL_SCRIPT} ${WRKSRC}/configuration/${_conf}.sample ${STAGEDIR}${ETCDIR}
	${LN} -sf ${ETCDIR}/${_conf} ${STAGEDIR}${WWWDIR}/configuration/${_conf}
.endfor

.for _inc in ${INC_FILES}
	${INSTALL_SCRIPT} ${WRKSRC}/include/${_inc}.sample ${STAGEDIR}${ETCDIR}
	${LN} -sf ${ETCDIR}/${_inc} ${STAGEDIR}${WWWDIR}/include/${_inc}
.endfor

# robots.txt link
	${LN} -sf ${ETCDIR}/robots.txt ${STAGEDIR}${WWWDIR}/www/robots.txt

# nginx link
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/nginx/includes
	${LN} -sf ${PREFIX}/etc/nginx/includes/freshports.org.conf ${STAGEDIR}${ETCDIR}/vhosts.conf

# logs
	${MKDIR} ${STAGEDIR}${FP_LOGDIR}

# syslog.conf
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/syslog.d
	${INSTALL_DATA} ${WRKDIR}/freshports-www.conf.syslog    ${STAGEDIR}${PREFIX}/etc/syslog.d/freshports-www.conf.sample

# newsyslog.conf
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d
	${INSTALL_DATA} ${WRKDIR}/freshports-www.conf.newsyslog ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d/freshports-www.conf.sample
	${INSTALL_DATA} ${WRKDIR}/php.conf.newsyslog            ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d/php.conf.sample

.include <bsd.port.post.mk>
