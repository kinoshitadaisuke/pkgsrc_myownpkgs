# $NetBSD$

DISTNAME=	# empty
PKGNAME=	meta-basictools-1.0
PKGREVISION=	0
CATEGORIES=	meta-pkgs shells graphics math science python
MASTER_SITES=	https://github.com/kinoshitadaisuke/pkgsrc_myownpkgs
DISTFILES=	# empty

MAINTAINER=	pkgsrc-users@NetBSD.org
HOMEPAGE=	https://github.com/kinoshitadaisuke/pkgsrc_myownpkgs
COMMENT=	Meta package for basic tools
LICENSE=	modified-bsd

META_PACKAGE=	yes

.include "../../mk/bsd.prefs.mk"

# Python setuptools
#DEPENDS+=	${PYPKGPREFIX}-setuptools>=0:../../pkgsrc_myownpkgs/py-setuptools

# security
DEPENDS+=	mozilla-rootcerts-openssl>=0:../../security/mozilla-rootcerts-openssl
DEPENDS+=	openssh>=0:../../security/openssh
DEPENDS+=	openssl>=0:../../security/openssl

# pkgtools
DEPENDS+=	pkg_alternatives>=0:../../pkgtools/pkg_alternatives
DEPENDS+=	pkgclean>=0:../../pkgtools/pkgclean
DEPENDS+=	pkgin>=0:../../pkgtools/pkgin

# pkgsrc_myownpkgs
DEPENDS+=	flatbuffers>=0:../../pkgsrc_myownpkgs/flatbuffers
DEPENDS+=	${EMACS_PKGNAME_PREFIX}yatex-mode>=0:../../pkgsrc_myownpkgs/yatex-mode

# shells
DEPENDS+=	fish>=0:../../shells/fish
DEPENDS+=	tcsh>=0:../../shells/tcsh
DEPENDS+=	zsh>=0:../../shells/zsh

# geography
DEPENDS+=	gdal-lib>=0:../../geography/gdal-lib

# archivers
DEPENDS+=	bzip2>=0:../../archivers/bzip2
DEPENDS+=	bzip3>=0:../../archivers/bzip3
DEPENDS+=	gtar>=0:../../archivers/gtar
DEPENDS+=	gzip>=0:../../archivers/gzip
DEPENDS+=	lha>=0:../../archivers/lha
DEPENDS+=	unzip>=0:../../archivers/unzip
DEPENDS+=	xz>=0:../../archivers/xz
DEPENDS+=	zip>=0:../../archivers/zip

# audio
DEPENDS+=	open_jtalk>=0:../../audio/open_jtalk
DEPENDS+=	open_jtalk-HTS_voice>=0:../../audio/open_jtalk-HTS_voice
DEPENDS+=	open_jtalk-MMDAgent_voice>=0:../../audio/open_jtalk-MMDAgent_voice

# converters
DEPENDS+=	base64>=0:../../converters/base64
DEPENDS+=	dos2unix>=0:../../converters/dos2unix
#DEPENDS+=	unix2dos>=0:../../converters/unix2dos

# devel
DEPENDS+=	git>=0:../../devel/git
DEPENDS+=	${EMACS_PKGNAME_PREFIX}php-mode>=0:../../devel/php-mode

# editors
.if ${MACHINE_ARCH} == "x86_64"
    DEPENDS+=	emacs30>=0:../../editors/emacs30
.elif ${MACHINE_ARCH} == "aarch64"
    DEPENDS+=	emacs29>=0:../../editors/emacs29
.else
    DEPENDS+=	emacs30>=0:../../editors/emacs30
.endif
DEPENDS+=	featherpad>=0:../../editors/featherpad
DEPENDS+=	helix>=0:../../editors/helix
DEPENDS+=	kakoune>=0:../../editors/kakoune
DEPENDS+=	micro>=0:../../editors/micro
DEPENDS+=	nano>=0:../../editors/nano
DEPENDS+=	neovim>=0:../../editors/neovim
DEPENDS+=	nvi>=0:../../editors/nvi
DEPENDS+=	reovim>=0:../../editors/reovim
DEPENDS+=	vile>=0:../../editors/vile
DEPENDS+=	vim>=0:../../editors/vim

# file systems
DEPENDS+=	fuse-exfat>=0:../../filesystems/fuse-exfat
DEPENDS+=	fuse-ext2>=0:../../filesystems/fuse-ext2

# lang
DEPENDS+=	gawk>=0:../../lang/gawk
DEPENDS+=	perl>=0:../../lang/perl5
#DEPENDS+=	python39>=0:../../lang/python39
#DEPENDS+=	python310>=0:../../lang/python310
#DEPENDS+=	python311>=0:../../lang/python311
#DEPENDS+=	python312>=0:../../lang/python312
#DEPENDS+=	python313>=0:../../lang/python313
#DEPENDS+=	python314>=0:../../lang/python314
DEPENDS+=	tcl>=0:../../lang/tcl

# meta-pkgs
DEPENDS+=	pkg_developer>=0:../../meta-pkgs/pkg_developer

# misc
DEPENDS+=	lv>=0:../../misc/lv

# net
DEPENDS+=	openntpd>=0:../../net/openntpd
DEPENDS+=	openvpn>=0:../../net/openvpn
DEPENDS+=	rsync>=0:../../net/rsync
DEPENDS+=	tigervnc>=0:../../net/tigervnc
DEPENDS+=	wget>=0:../../net/wget
DEPENDS+=	wget2>=0:../../net/wget2
DEPENDS+=	yt-dlp>=0:../../net/yt-dlp

# sysutils
DEPENDS+=	coreutils>=0:../../sysutils/coreutils
DEPENDS+=	estd>=0:../../sysutils/estd
DEPENDS+=	gkrellm>=0:../../sysutils/gkrellm
DEPENDS+=	lsof>=0:../../sysutils/lsof
DEPENDS+=	memtester>=0:../../sysutils/memtester
.if ${MACHINE_ARCH} == "i386" || ${MACHINE_ARCH} == "x86_64"
DEPENDS+=	memtestplus>=0:../../sysutils/memtestplus
.endif

# textproc
DEPENDS+=	${EMACS_PKGNAME_PREFIX}markdown-mode>=0:../../textproc/markdown-mode

# www
DEPENDS+=	curl>=0:../../www/curl

.include "../../editors/emacs/modules.mk"
.include "../../lang/gcc14-libjit/buildlink3.mk"
.include "../../lang/python/wheel.mk"
.include "../../mk/bsd.pkg.mk"
