PORTNAME=	freshsource
DISTVERSION=	2.3.16
PORTREVISION=	2
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMESUFFIX=	-www

MAINTAINER=	dan@langille.org
COMMENT=	For use by Dan Langille only
WWW=		https://github.com/FreshPorts/freshsource

LICENSE=	BSD2CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

RUN_DEPENDS=	freshports-www>=2.16.33:freshports/freshports-www \
		nginx>0:www/nginx

USES=		perl5 php

NO_BUILD=	YES

WANT_PGSQL=	client
USE_GITHUB=	yes
GH_ACCOUNT=	FreshPorts

SUB_FILES=	freshsource-www.conf.newsyslog.conf

# having these configuration files in different directories.. perhaps they should be consolidated.
# In the DISTFILE, these files will have a .sample extension. Leaving that suffix off here helps us create
# symlinks to the real file
CONF_FILES=	database.php vhosts.conf virtualhost-common.conf \
		virtualhost-common-ssl.conf

INC_FILES=	common.php

# FP_WWWDIR and FP_LINKS, shared with freshsource-www-dependencies
.include "${.CURDIR}/Makefile.links"

.include <bsd.port.pre.mk>

do-install:
	@${ECHO} "Installing in ${WWWDIR}"
	${MKDIR} ${STAGEDIR}${WWWDIR}
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/nginx/includes
	${MKDIR} ${STAGEDIR}${ETCDIR}

# we don't need this in here.
	${RM} ${WRKSRC}/README.md

# install everything +x, because it's easier
# .gitignore is for git checkouts only
	@(cd ${WRKSRC} && ${COPYTREE_BIN} . ${STAGEDIR}${WWWDIR} "! -name .gitignore")

# shown in FreshPorts other-copyrights.php by freshports_WebserverVersionComments()
	${ECHO_CMD} ${PKGVERSION} > ${STAGEDIR}${WWWDIR}/VERSION

# move configuration files to the right place
.for _conf in ${CONF_FILES}
	${MV} ${STAGEDIR}${WWWDIR}/configuration/${_conf}.sample ${STAGEDIR}${ETCDIR}
	${LN} -sf ${ETCDIR}/${_conf} ${STAGEDIR}${WWWDIR}/configuration/${_conf}
.endfor

.for _inc in ${INC_FILES}
	${MV} ${STAGEDIR}${WWWDIR}/include/${_inc}.sample ${STAGEDIR}${ETCDIR}
	${LN} -sf ${ETCDIR}/${_inc} ${STAGEDIR}${WWWDIR}/include/${_inc}
.endfor

# robots.txt link
	${MV} ${STAGEDIR}${WWWDIR}/configuration/robots.txt.sample ${STAGEDIR}${ETCDIR}
	${LN} -sf ${ETCDIR}/robots.txt ${STAGEDIR}${WWWDIR}/www/robots.txt

# newsyslog.conf
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d
	${INSTALL_DATA} ${WRKDIR}/freshsource-www.conf.newsyslog.conf ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d/freshsource-www.conf.sample

# symlinks into FreshPorts
.for _link in ${FP_LINKS}
	${LN} -sf ${FP_WWWDIR}/${_link} ${STAGEDIR}${WWWDIR}/${_link:H}
.endfor

.include <bsd.port.post.mk>
