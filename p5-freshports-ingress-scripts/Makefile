PORTNAME=	freshports-ingress-scripts
PORTVERSION=	2.3.35
PORTREVISION=	0
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMEPREFIX=	p5-

MAINTAINER=	dan@langille.org
COMMENT=	For use by Dan Langille only
WWW=		https://github.com/FreshPorts/ingress-scripts

USE_GITHUB=	yes
GH_ACCOUNT=	FreshPorts
GH_PROJECT=	ingress-scripts

CONFLICTS_INSTALL=	freshports-helper_scripts

NO_BUILD=	YES

SHEBANG_FILES=	index_pkgversions.py process_vuxml_import_temp_file.py

# USES, USERS, RUN_DEPENDS and so on, shared with p5-FreshPorts-Scripts-Dependencies
.include "${.CURDIR}/Makefile.depends"

# only this port needs these
USES+=		shebangfix
RUN_DEPENDS+=	p5-freshports-ingress-modules>=2.3.15:freshports/p5-freshports-ingress-modules

FP_DATADIR=		/var/db/freshports
FP_JAILS_DIR=		/jails
FP_JAIL_PATH=		${FP_JAILS_DIR}/freshports
INGRESS_DATADIR=	/var/db/ingress
FP_LIBEXEC=		libexec/freshports

#
# this line should match what you find in Jail/refresh-jail-scripts.sh in the ingress code
#
JAIL_SCRIPTS=	cat-descr.sh make-category-comment.sh \
		make-flavors-package-names.sh make-generate-plist.sh \
		make-master-port-test.sh make-master-sites-all.sh \
		make-option-depends.sh \
		make-pkg-message-in.sh make-port.sh make-showconfig.sh \
		realpath.sh vars.sh.sample 

CACHE_SUBDIRS=	daily html news ports spooling

PLIST_SUB+=	FP_DATADIR=${FP_DATADIR} \
		FP_JAIL_PATH=${FP_JAIL_PATH} \
		FP_JAILS_DIR=${FP_JAILS_DIR} \
		FP_LIBEXEC=${FP_LIBEXEC} \
		INGRESS_DATADIR=${INGRESS_DATADIR}

SUB_LIST+=	FP_LIBEXEC=${FP_LIBEXEC} \
		FP_LOGDIR=${FP_LOGDIR} \
		FRESHPORTS_GROUP=freshports \
		FRESHPORTS_USER=freshports \
		INGRESS_USER=ingress \
		LOGCHECK_GROUP=logcheck

SUB_FILES=	freshports-compare-daily-index.cron \
		freshports.conf.newsyslog.conf freshports.conf.syslog.conf

.include <bsd.port.pre.mk>

post-patch:
# config.sh.sample sources config_defaults.sh from SCRIPTDIR, and
# config_defaults.sh defaults SCRIPTDIR; both follow PREFIX
	${REINPLACE_CMD} -e 's|/usr/local/libexec/freshports|${PREFIX}/${FP_LIBEXEC}|' \
		${WRKSRC}/config.sh.sample ${WRKSRC}/config_defaults.sh
	${RM} ${WRKSRC}/config.sh.sample.bak ${WRKSRC}/config_defaults.sh.bak

do-install:
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/cron.d
	${RM} ${WRKSRC}/Makefile.PL
	@${ECHO} "Installing in ${PREFIX}/${FP_LIBEXEC}"
	${MKDIR} ${STAGEDIR}${PREFIX}/${FP_LIBEXEC}
	${MKDIR} ${STAGEDIR}${FP_JAIL_PATH}
	${MKDIR} ${STAGEDIR}${FP_JAIL_PATH}/etc

	${INSTALL_DATA} ${WRKDIR}/freshports-compare-daily-index.cron ${STAGEDIR}${PREFIX}/etc/cron.d/freshports-compare-daily-index

# install everything +x, because it's easier
	@(cd ${WRKSRC} && ${COPYTREE_BIN} . ${STAGEDIR}${PREFIX}/${FP_LIBEXEC})

# move configuration files to the right place
	${MKDIR} ${STAGEDIR}${ETCDIR}
	${MV}    ${STAGEDIR}${PREFIX}/${FP_LIBEXEC}/config.sh.sample  ${STAGEDIR}${ETCDIR}

# symlinks from code dir to ETCDIR
	${LN} -sf ${ETCDIR}/config.sh ${STAGEDIR}${PREFIX}/${FP_LIBEXEC}/config.sh

# install scripts into the jail directory
.for _script in ${JAIL_SCRIPTS}
	${INSTALL_SCRIPT} ${WRKSRC}/Jail/scripts/${_script} ${STAGEDIR}${FP_JAIL_PATH}
.endfor

# install the make.conf file
	${INSTALL_SCRIPT} ${WRKSRC}/Jail/files/etc/make.conf ${STAGEDIR}${FP_JAIL_PATH}/etc

# syslog.conf
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/syslog.d
	${INSTALL_DATA} ${WRKDIR}/freshports.conf.syslog.conf    ${STAGEDIR}${PREFIX}/etc/syslog.d/freshports.conf.sample

# newsyslog.conf
	${MKDIR} ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d
	${INSTALL_DATA} ${WRKDIR}/freshports.conf.newsyslog.conf ${STAGEDIR}${PREFIX}/etc/newsyslog.conf.d/freshports.conf.sample

.include <bsd.port.post.mk>
