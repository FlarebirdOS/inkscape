pkgname=inkscape
pkgver=1.4.2
_commit=2025-05-08_ebf0e940d0
pkgrel=1
pkgdesc="A vector-based drawing program - svg compliant"
url="https://inkscape.org/en/"
arch=('x86_64')
license=(
    'GPL-2.0-or-later'
    'LGPL-3.0-or-later'
    'MPL-1.1'
)
depends=(
    'graphicsmagick'
    'aspell'
    'gc'
    'gtkmm3'
    'libxslt'
    'gsl'
    'desktop-file-utils'
    'hicolor-icon-theme'
    'python-lxml'
    'python-numpy'
    'libwpg'
    'libvisio'
    'libwpd'
    'potrace'
    'python'
    'dbus-glib'
    'double-conversion'
    'gdl'
    'libcdr'
    'python-tinycss2'
    'poppler'
    'poppler-glib'
    'libxml2'
)
makedepends=(
    'boost'
    'cmake'
    'glib2-devel'
    'intltool'
)
source=(https://media.inkscape.org/dl/resources/file/${pkgname}-${pkgver}.tar.xz
    https://gitlab.com/inkscape/inkscape/-/commit/1fdfb889bba9ee146c8b826e97bc58a88cb1e529.diff
    https://gitlab.com/inkscape/inkscape/-/commit/ce52c5f96106ae5747171663a46831f21aa52d95.diff
    https://gitlab.com/mkov/inkscape/-/commit/f58ba5e7782a646dbdc87344fd42884deebad6e6.diff
    poppler25.10.diff)
sha256sums=(2000530c7917e5260c9e8575a7154ff6926643d2006487d714e304a963f0c782
    53cfa76d75f925fa55b2df5e6e37ea57542de76a7b20260e77e8266ce26d77c0
    78b141dcc5c1e48ce322b89513f1ebe96bd5764bf9f7c30d64be677b8e9f19fb
    dd3441893513c7754e0f08917c8506d1a4321896f4cb03ddeaa7ad06a4e17ef8
    edbb9c17c0a3df228eda9722475e6c38b2186e47b6fcfb204bc591f0c42f8a00)

prepare() {
    cd ${pkgname}-${pkgver}_${_commit}
    # poppler 25.06 needed
    patch -p1 -i ${srcdir}/1fdfb889bba9ee146c8b826e97bc58a88cb1e529.diff
    # poppler 25.07 needed
    patch -p1 -i ${srcdir}/ce52c5f96106ae5747171663a46831f21aa52d95.diff
    # poppler 25.09 needed
    patch -p1 -i ${srcdir}/f58ba5e7782a646dbdc87344fd42884deebad6e6.diff
    # poppler 25.10 needed
    patch -p1 -i ${srcdir}/poppler25.10.diff
}

build() {
    cd ${pkgname}-${pkgver}_${_commit}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D WITH_LIBCDR=ON
        -D ENABLE_POPPLER=ON
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}_${_commit}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
