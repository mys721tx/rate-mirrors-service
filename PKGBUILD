# Maintainer: Yishen Miao <mys721tx@gmail.com>

pkgname=rate-mirrors-service
pkgver=0.1.0
pkgrel=1
pkgdesc="Systemd service/timer integration for rate-mirrors"
arch=('any')
url="https://github.com/mys721tx/rate-mirrors-service"
license=('GPL-3.0')
depends=('rate-mirrors' 'systemd')
backup=(
  'etc/default/rate-mirrors'
)
source=("${pkgname}-${pkgver}.tar.gz::https://github.com/mys721tx/rate-mirrors-service/archive/refs/tags/v${pkgver}.tar.gz")
sha256sums=('SKIP')

prepare() {
  declare -f post_install post_upgrade > "${startdir}/${pkgname}.install"
}

package() {
  cd "${srcdir}/${pkgname}-${pkgver}"

  install -Dm644 rate-mirrors@.service \
    "${pkgdir}/usr/lib/systemd/system/rate-mirrors@.service"
  install -Dm644 rate-mirrors@.timer \
    "${pkgdir}/usr/lib/systemd/system/rate-mirrors@.timer"

  install -Dm644 rate-mirrors.default \
    "${pkgdir}/etc/default/rate-mirrors"
}

post_install() {
  cat <<'EOM'
==> rate-mirrors-service installed.
==> Note: the shipped default config (/etc/default/rate-mirrors)
==> targets Arch Linux mirrors. For other repos, create
==> per-instance overrides in /etc/default/rate-mirrors-%i.
EOM
}

post_upgrade() {
  post_install
}
