PORTNAME=	freshports
PORTVERSION=	2.2.3
PORTREVISION=	3
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMESUFFIX=	-www-dependencies
DISTFILES=	# none
EXTRACT_ONLY=	# none

MAINTAINER=	dan@langille.org
COMMENT=	For use by Dan Langille only
WWW=		https://github.com/FreshPorts/

USES=		perl5 php python






WANT_PGSQL=	client plperl

USE_PHP=	ctype dom exif fileinfo filter gd gettext hash iconv intl json \
		mbstring opcache pgsql phar posix session simplexml tokenizer \
		xml xmlreader xmlwriter zip zlib

USERS=		freshports www
GROUPS=		${USERS}






FP_LOGDIR=	/var/log/freshports

PLIST_SUB+=	FP_DATADIR=${FP_DATADIR} \
		FP_LOGDIR=${FP_LOGDIR}

SUB_LIST+=	FP_LOGDIR=${FP_LOGDIR} \
		FRESHPORTS_USER=freshports

SUB_LIST+=	LOGCHECK_GROUP=logcheck

SUB_FILES=	freshports-www.conf.newsyslog.conf \
		freshports-www.conf.syslog.conf

# having these configuration files in different directories.. perhaps they should be consolidated.
# In the DISTFILE, these files will have a .sample extension. Leaving that suffix off here helps us create
# symlinks to the real file
CONF_FILES=	config.sh database.php freshports.conf.php freshports.net.conf \
		robots.txt status-config.php vhosts.conf \
		virtualhost-common.conf virtualhost-common-ssl.conf
INC_FILES=	common.php constants.local.php

RUN_DEPENDS+=	${PYTHON_PKGNAMEPREFIX}freshports-fp-listen>=1.0.2:freshports/py-freshports-fp-listen@${PY_FLAVOR} \
		gettext-tools>0:devel/gettext-tools \
		libucl>0:textproc/libucl \
		nginx:www/nginx \
		${PHP_PKGNAMEPREFIX}bacon-qr-code>=3.1.1:graphics/php-bacon-qr-code@${PHP_FLAVOR} \
		${PHP_PKGNAMEPREFIX}laminas-feed>=2.26:www/php-laminas-feed@${PHP_FLAVOR} \
		${PHP_PKGNAMEPREFIX}lbuchs-webauthn>=2.2.0:security/php-lbuchs-webauthn@${PHP_FLAVOR} \
		${PHP_PKGNAMEPREFIX}url-highlight>=4.0.1:www/php-url-highlight@${PHP_FLAVOR} \
		php${PHP_VER}-pear-HTML_Page2>0:devel/pear-HTML_Page2 \
		php${PHP_VER}-pear-Pager>0:devel/pear-Pager \
		phpmailer6>0:mail/phpmailer6

# these are useful to have
RUN_DEPENDS+=	${PYTHON_PKGNAMEPREFIX}psycopg2>0:databases/py-psycopg2 \
		git>0:devel/git \
		libucl>0:textproc/libucl \
		subversion>0:devel/subversion \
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
