PORTNAME=	freshports
PORTVERSION=	2.2.3
PORTREVISION=	4
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMESUFFIX=	-www-dependencies
DISTFILES=	# none
EXTRACT_ONLY=	# none

MAINTAINER=	dan@langille.org
COMMENT=	For use by Dan Langille only
WWW=		https://github.com/FreshPorts/

PLIST_SUB+=	FP_DATADIR=${FP_DATADIR} \
		FP_LOGDIR=${FP_LOGDIR}

SUB_FILES=	freshports-www.conf.newsyslog.conf \
		freshports-www.conf.syslog.conf

# USES, USERS, RUN_DEPENDS, CONF_FILES and so on, shared with freshports-www
.include "${.CURDIR}/../freshports-www/Makefile.depends"

# only this port has this one
CONF_FILES+=	status-config.php

# these are useful to have
RUN_DEPENDS+=	git>0:devel/git \
		sudo>0:security/sudo

NO_BUILD=	YES

.include <bsd.port.pre.mk>

do-install:
	@${ECHO} "Installing in ${WWWDIR}"
	${MKDIR} ${STAGEDIR}${WWWDIR}/www
	${MKDIR} ${STAGEDIR}${FP_DATADIR}
	${MKDIR} ${STAGEDIR}${FP_DATADIR}/cache
	${MKDIR} ${STAGEDIR}${FP_DATADIR}/cache/daily
	${MKDIR} ${STAGEDIR}${FP_DATADIR}/cache/general
	${MKDIR} ${STAGEDIR}${FP_DATADIR}/cache/news
	${MKDIR} ${STAGEDIR}${FP_DATADIR}/cache/pages
	${MKDIR} ${STAGEDIR}${FP_DATADIR}/cache/ports
	${MKDIR} ${STAGEDIR}${FP_DATADIR}/signals
	${MKDIR} ${STAGEDIR}${FP_DATADIR}/tmp

	${MKDIR} ${STAGEDIR}${WWWDIR}/configuration
	${MKDIR} ${STAGEDIR}${WWWDIR}/include

# move configuration files to the right place
	${MKDIR} ${STAGEDIR}${ETCDIR}
.for _conf in ${CONF_FILES}
#	${INSTALL_SCRIPT} ${WRKSRC}/configuration/${_conf}.sample ${STAGEDIR}${ETCDIR}
	${LN} -sf ${ETCDIR}/${_conf} ${STAGEDIR}${WWWDIR}/configuration/${_conf}
.endfor

.for _inc in ${INC_FILES}
#	${INSTALL_SCRIPT} ${WRKSRC}/include/${_inc}.sample ${STAGEDIR}${ETCDIR}
	${LN} -sf ${ETCDIR}/${_inc} ${STAGEDIR}${WWWDIR}/include/${_inc}
.endfor

# robots.txt link
	${INSTALL_SCRIPT} ${FILESDIR}/robots.txt.sample ${STAGEDIR}${ETCDIR}/robots.txt
	${LN} -sf ${ETCDIR}/robots.txt ${STAGEDIR}${WWWDIR}/www/robots.txt

# nginx link
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/nginx/includes
	${LN} -sf ${ETCDIR}/vhosts.conf.nginx ${STAGEDIR}${PREFIX}/etc/nginx/includes/freshports.conf

# logs
	${MKDIR} ${STAGEDIR}${FP_LOGDIR}

# syslog.conf
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/syslog.d
	${INSTALL_DATA} ${WRKDIR}/freshports-www.conf.syslog.conf    ${STAGEDIR}${PREFIX}/etc/syslog.d/freshports-www.conf.sample

# newsyslog.conf
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d
	${INSTALL_DATA} ${WRKDIR}/freshports-www.conf.newsyslog.conf ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d/freshports-www.conf.sample
#	${INSTALL_DATA} ${WRKDIR}/php.conf.newsyslog            ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d/php.conf.sample

.include <bsd.port.post.mk>
