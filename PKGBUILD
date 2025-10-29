pkgname=plasma-browser-integration
pkgver=6.5.0
pkgrel=1
pkgdesc="Components necessary to integrate browsers into the Plasma Desktop"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glibc'
    'plasma-activities'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'kdbusaddons'
    'kfilemetadata'
    'ki18n'
    'kio'
    'kjobwidgets'
    'kservice'
    'kstatusnotifieritem'
    'plasma-workspace'
    'purpose'
    'qt6-qtbase'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(1f0143ca094bacc30fb6985854e9c8fbd92d14953b3bb31219322ba331709dff)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D INSTALL_CHROME_MANIFEST=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
