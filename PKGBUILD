pkgname=simdjson
pkgver=4.2.4
pkgrel=2
pkgdesc="A C++ library to see how fast we can parse JSON with complete validation."
arch=('x86_64')
url="https://github.com/simdjson/simdjson"
license=('Apache-2.0')
depends=('gcc-libs')
makedepends=('cmake')
source=(https://github.com/simdjson/simdjson/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(6f942d018561a6c30838651a386a17e6e4abbfc396afd0f62740dea1810dedea)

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
