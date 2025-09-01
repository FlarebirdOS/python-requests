pkgname=python-requests
pkgver=2.32.5
pkgrel=1
pkgdesc="Python HTTP for Humans"
arch=('x86_64')
url="https://requests.readthedocs.io"
license=('Apache-2.0')
depends=(
    'ca-certificates'
    'python-charset-normalizer'
    'python-idna'
    'python-urllib3'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/psf/requests/releases/download/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz
    https://www.linuxfromscratch.org/patches/downloads/${pkgname#*-}/requests-use_system_certs-1.patch)
sha256sums=(dbba0bac56e100853db0ea71b82b4dfd5fe2bf6d3754a8893c3af500cec7d7cf
    4b0ea59b07540df3271929704332853daaa8ef50b445ee0ee4d88f6a968cddaf)

prepare() {
    cd  ${pkgname#*-}-${pkgver}

    patch -Np1 -i ${srcdir}/requests-use_system_certs-1.patch
}

build() {
    cd  ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd  ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
