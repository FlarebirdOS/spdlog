pkgname=spdlog
pkgver=1.16.0
pkgrel=1
pkgdesc="Very fast, header-only/compiled, C++ logging library"
arch=('x86_64')
url="https://github.com/gabime/spdlog"
license=('MIT')
depends=(
    'fmt'
    'gcc-libs'
    'glibc'
)
makedepends=(
    'cmake'
    'catch2'
)
source=(https://github.com/gabime/spdlog/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    spdlog_fmt_external.patch)
sha256sums=(8741753e488a78dd0d0024c980e1fb5b5c85888447e309d9cb9d949bdb52aa3e
    a0eb34b7c6920f0db2587460071f53372663c191cdfe34bf5ea2704c309c745f)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -p1 < ${srcdir}/spdlog_fmt_external.patch
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D SPDLOG_BUILD_BENCH=OFF
        -D SPDLOG_FMT_EXTERNAL=ON
        -D SPDLOG_BUILD_SHARED=ON
        -D SPDLOG_BUILD_TESTS=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
