pkgname=dh-make
pkgver=2.202503
pkgrel=1
pkgdesc="Tool that converts source archives into Debian package source"
arch=('x86_64')
url="https://salsa.debian.org/debian/dh-make"
license=('GPL-3.0-or-later')
depends=(
    'debhelper'
    'dpkg'
    'python'
)
makedepends=('git')
source=(git+https://salsa.debian.org/debian/dh-make.git#tag=debian/$pkgver)
sha256sums=(73f8f9f238006f2e0196ca50d34b10e7d3a465103dbeed0e739360865e0afe0a)

package() {
    cd ${pkgname}

    mkdir -p ${pkgdir}/usr/bin ${pkgdir}/usr/share/debhelper/dh_make/
    install -m 755 dh_make.py ${pkgdir}/usr/bin/dh_make
    install -m 755 dh_makefont ${pkgdir}/usr/bin
    cp -a lib/* ${pkgdir}/usr/share/debhelper/dh_make/

    # Fix permissions of rules files
    find ${pkgdir}/usr/share/debhelper/dh_make \
        -type f -name 'rules*' \
        -exec chmod 755 '{}' ';'

    find ${pkgdir}/usr/share/debhelper/dh_make/debian \
        -type f -name '*.ex' \
        -exec chmod 755 '{}' ';'

    install -Dm644 dh_make.1 ${pkgdir}/usr/share/man/man8/dh_make.8
}
