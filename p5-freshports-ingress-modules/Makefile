PORTNAME=	freshports-ingress-modules
PORTVERSION=	2.3.12
PORTREVISION=	0
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMEPREFIX=	p5-

MAINTAINER=	dan@langille.org
COMMENT=	For use by Dan Langille only
WWW=		https://github.com/FreshPorts/ingress-modules

NO_BUILD=	YES

USE_GITHUB=	yes
GH_ACCOUNT=	FreshPorts
GH_PROJECT=	ingress-modules

BUILD_DEPENDS=	${PYTHON_PKGNAMEPREFIX}psycopg2>0:databases/py-psycopg2

RUN_DEPENDS+=	p5-Class-Observable>0:devel/p5-Class-Observable \
		p5-Date-Calc>0:devel/p5-Date-Calc \
		p5-DBD-Pg>0:databases/p5-DBD-Pg \
		p5-Email-Address-XS>0:mail/p5-Email-Address-XS \
		p5-Email-MIME>0:mail/p5-Email-MIME \
		p5-Email-Sender>0:mail/p5-Email-Sender \
		p5-Email-Stuffer>0:mail/p5-Email-Stuffer \
		p5-IO-Socket-SSL>0:security/p5-IO-Socket-SSL \
		p5-libwww>0:www/p5-libwww \
		p5-List-MoreUtils>0:lang/p5-List-MoreUtils \
		p5-Readonly>0:devel/p5-Readonly \
		p5-Text-Unidecode>0:converters/p5-Text-Unidecode \
		p5-TimeDate>0:devel/p5-TimeDate \
		p5-Unix-Syslog>0:sysutils/p5-Unix-Syslog \
		p5-XML-Node>0:textproc/p5-XML-Node \
		p5-XML-Writer>0:textproc/p5-XML-Writer \
		sudo>0:security/sudo

WANT_PGSQL=	client
USES=		perl5 pgsql python
USE_PERL5=	configure

USERS=		freshports ingress
GROUPS=		${USERS}

FP_DATADIR=		/var/db/freshports
INGRESS_DATADIR=	/var/db/ingress
ETCDIR=			${PREFIX}/etc/freshports
FP_LOGDIR=		/var/log/freshports

CACHE_SUBDIRS=	daily html news ports spooling

SUB_LIST+=	FP_LOGDIR=${FP_LOGDIR} \
		FRESHPORTS_GROUP=freshports \
		FRESHPORTS_USER=freshports

# config.pm (host settings) and config_secrets.pm (database passwords)
# are per-host files kept in ETCDIR; the code finds them through symlinks
# in its own directory.  config_defaults.pm is code: installed and replaced
# like any other module.
CONF_FILES=	config.pm config_secrets.pm

.include <bsd.port.pre.mk>

post-patch:
# config_defaults.pm names the scripts directory; follow PREFIX
	${REINPLACE_CMD} -e 's|/usr/local/libexec/freshports|${PREFIX}/libexec/freshports|' \
		${WRKSRC}/config_defaults.pm
	${RM} ${WRKSRC}/config_defaults.pm.bak

post-install:
# move configuration files to the right place
	${MKDIR} ${STAGEDIR}${ETCDIR}
.for _conf in ${CONF_FILES}
	${INSTALL_DATA} ${WRKSRC}/${_conf}.sample ${STAGEDIR}${ETCDIR}

# symlinks from code dir to ETCDIR
	${LN} -sf ${ETCDIR}/${_conf} ${STAGEDIR}/${SITE_PERL}/FreshPorts
.endfor

.include <bsd.port.post.mk>
