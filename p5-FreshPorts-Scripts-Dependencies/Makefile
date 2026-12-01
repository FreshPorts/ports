# Created by: Dan Langille <dan@langille.org>
#
# Install the ports needed by FreshPorts ingress scripts, for hosts which
# run ingress-scripts from a git checkout instead of the
# p5-freshports-ingress-scripts package.
#
# Copyright (c) 2002-2026 Dan Langille
#

PORTNAME=	FreshPorts-Scripts-Dependencies
PORTVERSION=	1.0.8
PORTREVISION=	0
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMEPREFIX=	p5-
DISTFILES=	# none
EXTRACT_ONLY=	# none

MAINTAINER=	dan@langille.org
COMMENT=	For use by Dan Langille only
WWW=		https://github.com/FreshPorts/

NO_BUILD=	YES
NO_INSTALL=	YES

# Keep RUN_DEPENDS the same as p5-freshports-ingress-scripts's, with
# p5-FreshPorts-Modules-Dependencies in place of the modules package.
RUN_DEPENDS+=	${PYTHON_PKGNAMEPREFIX}psycopg2>0:databases/py-psycopg2@${PY_FLAVOR} \
		${PYTHON_PKGNAMEPREFIX}pygit2>0:devel/py-pygit2 \
		git-lite>0:devel/git@lite \
		logcheck>0:security/logcheck \
		p5-DBD-Pg>0:databases/p5-DBD-Pg \
		p5-File-Temp>0:devel/p5-File-Temp \
		p5-FreshPorts-Modules-Dependencies>0:freshports/p5-FreshPorts-Modules-Dependencies \
		p5-IO-String>0:devel/p5-IO-String \
		p5-Text-CSV_XS>0:textproc/p5-Text-CSV_XS \
		p5-Text-Wrapper>0:textproc/p5-Text-Wrapper \
		p5-XML-DOM-XPath>=0:textproc/p5-XML-DOM-XPath \
		p5-XML-Writer>0:textproc/p5-XML-Writer \
		sudo>0:security/sudo

WANT_PGSQL=	client
USES=		perl5 pgsql python

USERS=		freshports ingress
GROUPS=		${USERS}

ETCDIR=		${PREFIX}/etc/freshports
FP_LOGDIR=	/var/log/freshports

PLIST_SUB+=	FP_LOGDIR=${FP_LOGDIR}

.include <bsd.port.mk>
