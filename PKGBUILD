pkgname=simdjson
pkgver=4.0.7
pkgrel=1
pkgdesc="A C++ library to see how fast we can parse JSON with complete validation."
arch=('x86_64')
url="https://github.com/simdjson/simdjson"
license=('Apache-2.0')
depends=('gcc-libs')
makedepends=('cmake')
source=(https://github.com/simdjson/simdjson/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(d2d15490605858d3dd42e90d25e0fde31c53446b7d3cde9ef334449236927916)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D CPM_USE_LOCAL_PACKAGES=ON
        -D SIMDJSON_DEVELOPER_MODE=ON
        -D SIMDJSON_ALLOW_DOWNLOADS=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
