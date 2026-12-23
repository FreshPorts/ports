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

# USES, USERS, RUN_DEPENDS and so on, shared with p5-freshports-ingress-scripts
.include "${.CURDIR}/../p5-freshports-ingress-scripts/Makefile.depends"

# in place of the p5-freshports-ingress-modules package
RUN_DEPENDS+=	p5-FreshPorts-Modules-Dependencies>0:freshports/p5-FreshPorts-Modules-Dependencies

PLIST_SUB+=	FP_LOGDIR=${FP_LOGDIR}

.include <bsd.port.mk>
