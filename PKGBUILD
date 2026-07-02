 # Maintainer: DarkXero <info@techxero.com>

pkgname=misc-hooks
pkgdesc="Various Necessary Hooks."
pkgver=1.0
pkgrel=1
arch=('any')
license=('GPL')
depends=(coreutils efibootmgr gawk grep lsb-release)

url=https://github.com/xerolinuxDev/$pkgname
_url="https://raw.githubusercontent.com/xerolinux/$pkgname/main"

source=(
  $_url/reboot-checker.hook
  $_url/reboot-check
  $_url/reboot-notify
)

package() {
  cd $srcdir

  install -d $pkgdir/usr/share/libalpm/hooks
  echo "Install reboot-scripts"
  install -Dm755 reboot-check           $pkgdir/usr/local/bin/reboot-check
  install -Dm755 reboot-notify          $pkgdir/usr/local/bin/reboot-notify
  install -Dm644 reboot-checker.hook    $pkgdir/usr/share/libalpm/hooks/reboot-checker.hook

}
