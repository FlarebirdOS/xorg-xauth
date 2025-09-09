pkgname=xorg-xauth
pkgver=1.1.4
pkgrel=1
pkgdesc="X.Org authorization settings program"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/app/xauth"
license=('MIT-open-group')
groups=('xorg-apps' 'xorg')
depends=(
    'glibc'
    'libx11'
    'libxau'
    'libxext'
    'libxmu'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(e9318141464ad7b4dc0f8564a580f0d20f977c85a388cc40d5a766206151c690)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
