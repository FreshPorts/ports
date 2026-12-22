PORTNAME=	freshports
DISTVERSION=	2.16.48
PORTREVISION=	0
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMESUFFIX=	-www

MAINTAINER=	dan@langille.org
COMMENT=	For use by Dan Langille only
WWW=		https://github.com/FreshPorts/freshports

LICENSE=	BSD2CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

USES=		perl5 php python

USE_GITHUB=	yes
GH_ACCOUNT=	FreshPorts

NO_BUILD=	YES

WANT_PGSQL=	client plperl

USE_PHP=	ctype dom exif fileinfo filter gd gettext hash iconv intl json \
		mbstring opcache pgsql phar posix session simplexml tokenizer \
		xml xmlreader xmlwriter zip zlib

USERS=		freshports www
GROUPS=		${USERS}

SUB_LIST+=	FRESHPORTS_USER=freshports

SUB_FILES=	freshports-www.conf.newsyslog freshports-www.conf.syslog \
		php.conf.newsyslog

FP_LOGDIR=	/var/log/freshports

SUB_LIST+=	FP_LOGDIR=${FP_LOGDIR}

SUB_LIST+=	LOGCHECK_GROUP=logcheck

# having these configuration files in different directories.. perhaps they should be consolidated.
# In the DISTFILE, these files will have a .sample extension. Leaving that suffix off here helps us create
# symlinks to the real file
CONF_FILES=	config.sh database.php freshports.conf.php freshports.net.conf \
		robots.txt vhosts.conf vhosts.conf.nginx \
		virtualhost-common.conf virtualhost-common-ssl.conf
INC_FILES=	common.php constants.local.php

RUN_DEPENDS+=	${PHP_PKGNAMEPREFIX}bacon-qr-code>=3.1.1:graphics/php-bacon-qr-code@${PHP_FLAVOR} \
		${PHP_PKGNAMEPREFIX}laminas-feed>=2.26:www/php-laminas-feed@${PHP_FLAVOR} \
		${PHP_PKGNAMEPREFIX}lbuchs-webauthn>=2.2.0:security/php-lbuchs-webauthn@${PHP_FLAVOR} \
		${PHP_PKGNAMEPREFIX}url-highlight>=4.0.1:www/php-url-highlight@${PHP_FLAVOR} \
		${PYTHON_PKGNAMEPREFIX}freshports-fp-listen>=1.0.2:freshports/py-freshports-fp-listen@${PY_FLAVOR} \
		gettext-tools>0:devel/gettext-tools \
		libucl>0:textproc/libucl \
		nginx:www/nginx \
		php${PHP_VER}-pear-HTML_Page2>0:devel/pear-HTML_Page2 \
		php${PHP_VER}-pear-Pager>0:devel/pear-Pager \
		phpmailer6>0:mail/phpmailer6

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
