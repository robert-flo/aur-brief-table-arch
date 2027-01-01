pkgname=brief-table
pkgver=0.1.0
pkgrel=1
_commit='801e9df24cd082207635a40442e456251166a2a2'
pkgdesc='Go terminal table renderer for the brief workflow'
arch=('x86_64')
url='https://github.com/robert-flo/aur-brief-table'
license=('MIT')
options=('!debug')
makedepends=('go')
source=(
  "${pkgname}-${_commit}.tar.gz::${url}/archive/${_commit}.tar.gz"
)
sha256sums=(
  'bf6d7bcaf00577fe3b82dc1fa55224634f3a822d5b65154feb13b22b2f5a72a8'
)

build() {
  cd "${srcdir}/aur-${pkgname}-${_commit}"
  export CGO_ENABLED=0
  go build -trimpath -o brief-table .
}

package() {
  local source_dir="${srcdir}/aur-${pkgname}-${_commit}"
  install -Dm755 "${source_dir}/brief-table" "${pkgdir}/usr/bin/brief-table"
  install -Dm644 "${source_dir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
