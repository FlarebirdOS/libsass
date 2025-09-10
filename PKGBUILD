pkgname=libsass
pkgver=3.6.6
pkgrel=1
pkgdesc="C implementation of Sass CSS preprocessor (library)"
arch=('x86_64')
url="https://sass-lang.com/libsass"
license=('MIT')
source=(https://github.com/sass/libsass/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(11f0bb3709a4f20285507419d7618f3877a425c0131ea8df40fe6196129df15d)

prepare() {
    cd ${pkgname}-${pkgver}

    autoreconf -i
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    export LIBSASS_VERSION=${pkgver}

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}