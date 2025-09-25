pkgname=libconfig
pkgver=1.8.1
pkgrel=1
pkgdesc="C/C++ Configuration File Library"
arch=('x86_64')
url="https://github.com/hyperrealm/libconfig"
license=('LGPL-2.1-only')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=('texinfo')
source=(https://github.com/hyperrealm/libconfig/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(e95798d2992a66ecd547ce3651d7e10642ff2211427c43a7238186ff4c372627)

prepare() {
    cd ${pkgname}-${pkgver}

    autoreconf -fiv
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    rm ${pkgdir}/usr/share/info/dir
}
