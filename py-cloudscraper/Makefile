# $NetBSD$

DISTNAME=	cloudscraper-1.2.71
PKGNAME=	${PYPKGPREFIX}-${DISTNAME}
CATEGORIES=	python net
MASTER_SITES=	${MASTER_SITE_PYPI:=c/cloudscraper/}

MAINTAINER=	pkgsrc-users@NetBSD.org
HOMEPAGE=	https://github.com/venomous/cloudscraper
COMMENT=	A Python module to bypass Cloudflare's anti-bot page
LICENSE=	mit

DEPENDS+=	${PYPKGPREFIX}-pyparsing>=2.4.7:../../devel/py-pyparsing
DEPENDS+=	${PYPKGPREFIX}-requests>=2.9.2:../../devel/py-requests
DEPENDS+=	${PYPKGPREFIX}-requests-toolbelt>=0.9.1:../../devel/py-requests-toolbelt
DEPENDS+=	${PYPKGPREFIX}-OpenSSL>=24.0.0:../../security/py-OpenSSL
DEPENDS+=	${PYPKGPREFIX}-cryptodome>=3.20.0:../../security/py-cryptodome
DEPENDS+=	${PYPKGPREFIX}-websocket-client>=1.7.0:../../www/py-websocket-client
DEPENDS+=	${PYPKGPREFIX}-brotli>=1.1.0:../../archivers/py-brotli
DEPENDS+=	${PYPKGPREFIX}-certifi>=2024.2.2:../../security/py-certifi
DEPENDS+=	${PYPKGPREFIX}-js2py>=0.74:../../pkgsrc_myownpkgs/py-js2py

USE_LANGUAGES=	# none

.include "../../lang/python/wheel.mk"
.include "../../mk/bsd.pkg.mk"
