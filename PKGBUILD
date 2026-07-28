# Maintainer: Your Name <you@example.com>
pkgname=sysstatus
pkgver=1.0.0
pkgrel=1
pkgdesc="A CLI toolkit for viewing system status: CPU, memory, disk, processes, devices, and more"
arch=('x86_64')
url="https://github.com/SaisakthiM/sysstatus"
license=('MIT')
depends=('gcc-libs')
makedepends=('gcc')
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('0019dfc4b32d63c1392aa264aed2253c1e0c2fb09216f8e2cc269bbfb8bb49b5')  # replace with real checksum before submitting, see notes below

build() {
    cd "$pkgname-$pkgver"
    make
}

package() {
    cd "$pkgname-$pkgver"
    make DESTDIR="$pkgdir" PREFIX=/usr install
}
