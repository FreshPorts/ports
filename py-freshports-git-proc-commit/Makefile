PORTNAME=	freshports-git-proc-commit
PORTVERSION=	0.2.10
PORTREVISION=	1
CATEGORIES=	freshports
MASTER_SITES=	# none
PKGNAMEPREFIX=	${PYTHON_PKGNAMEPREFIX}

MAINTAINER=	dan@langille.org
COMMENT=	Process git commits into XML
WWW=		https://github.com/FreshPorts/git_proc_commit

NO_BUILD=	YES

# USES and RUN_DEPENDS, shared with py-freshports-git-proc-commit-dependencies
.include "${.CURDIR}/Makefile.depends"

# only this port needs this
USES+=		shebangfix

USE_GITHUB=	yes
GH_ACCOUNT=	FreshPorts
GH_PROJECT=	git_proc_commit

SHEBANG_FILES=	git-to-freshports/git-to-freshports-xml.py
SCRIPTS=	check_git.sh git-delta.sh \
		git-range-of-commits.sh git-single-commit.sh \
		git-to-freshports-xml.py

.include <bsd.port.pre.mk>

do-install:
	${MKDIR} ${STAGEDIR}${PREFIX}/libexec/freshports

# install everything +x, because it's easier
.for _script in ${SCRIPTS}
	${INSTALL_SCRIPT} ${WRKSRC}/git-to-freshports/${_script} ${STAGEDIR}${PREFIX}/libexec/freshports
.endfor

.include <bsd.port.post.mk>
