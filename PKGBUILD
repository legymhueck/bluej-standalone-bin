# Maintainer: MicLeh <[EMAIL_ADDRESS]>
pkgname=bluej-standalone-bin
pkgver=6.0.1
pkgrel=1
pkgdesc="Standalone repackaging of bluej IDE with bundled JDK and JavaFX"
arch=('x86_64')
url="https://www.bluej.org"
license=('GPL2' 'Apache' 'BSD' 'CDDL' 'CPL' 'custom')
provides=('bluej-standalone-bin')
conflicts=('bluej')

depends=(
  'bash'
  'gtk3'
  'libglvnd'
  'alsa-lib'
  'libxtst'
  'libxi'
  'libxrender'
  'libxrandr'
  'libxext'
  'fontconfig'
  'freetype2'
)
makedepends=('unzip')

source=(
  'bluej'
  'bluej-module'
  'bluej.desktop'
  'bluej.xml'
  'BlueJ-generic-6.0.1.jar::https://github.com/k-pet-group/BlueJ-Greenfoot/releases/download/BLUEJ-RELEASE-6.0.1/BlueJ-generic-6.0.1.jar'
  'openjdk-21.0.12_linux-x64_bin.tar.gz::https://download.oracle.com/java/21/archive/jdk-21.0.12_linux-x64_bin.tar.gz'
  'openjfx-21.0.12_linux-x64_bin-sdk.zip::https://download2.gluonhq.com/openjfx/21.0.12/openjfx-21.0.12_linux-x64_bin-sdk.zip'
)

b2sums=('87a64c7de1c2c210ec76e5beb2815468b4489451833f18a49248bd74d499927341f0319ea09bae73f5b12a04af3384400e6dbb57a9ca45236bd156d1722c635e'
        '864a9b3f3e2cb543bfd3516304f1398bb501e02a107d51f65c581eb7e6a6417f855f455ca36b4184d376698b6f93e2625274e1c657294e4e60958f5d9f1ddbb7'
        '48374b148326865e4c231bdd86703927aebb0139ae2f7cba98ea62c8af329fdf48a2275225ecbd100f51d30ac7abd0dcc2ba13fa66a785fc027726b78ca098c6'
        '69f2c4d16d34f9508da44e95357e84470593e9af4116f08b47c7b9d799f91505c5657ce2b52c04e79d80528b148509416b3d90460bc2ac544a21eece002e4635'
        '3cb337f9600a580a196c71667dc8fd23a9a662ba8f920833fece0e4e90881e9f10ae74d2f7e3c9d2536a7dd852ed9a7bc70d17cb5cdee3dcb3dbb587b3ee5408'
        '22aba51ef3a2838a275b4133a1330eb2554bc888ffcf4d84ee18d8404a6cc5e305d594c7841e9e5524144bb75c2a097fe534bc7b1b30aa51807a538833cf91d5'
        '2c4b7d6dd8a57feca6b09e401db2f5a8f4b8329735ac4e6258ea215f094be0e6d89260aa84911ab37a8999a1eef38b4c15b296785a95b700d9dce5b4b52edb80')

noextract=(
  'BlueJ-generic-6.0.1.jar'
  'openjfx-21.0.12_linux-x64_bin-sdk.zip'
)

prepare() {
  cd "$srcdir"

  unzip -o "BlueJ-generic-6.0.1.jar" bluej-dist.jar

  mkdir -p bluej-app
  unzip -o bluej-dist.jar -d bluej-app

  unzip -o "openjfx-21.0.12_linux-x64_bin-sdk.zip"
}

package() {
  cd "$srcdir"

  # --- bluej application files ---
  install -dm755 "${pkgdir}/opt/bluej"
  cp -a bluej-app/. "${pkgdir}/opt/bluej/"

  # --- Bundled JDK ---
  cp -a "${srcdir}/jdk-21.0.12" "${pkgdir}/opt/bluej/jdk"
  find "${pkgdir}/opt/bluej/jdk" -type f -name '*.so' -exec chmod 755 {} +

  # --- Bundled JavaFX SDK ---
  cp -a "${srcdir}/javafx-sdk-21.0.12" "${pkgdir}/opt/bluej/javafx"

  # --- Launchers (classpath/default and module variant) ---
  install -Dm755 "${srcdir}/bluej"         "${pkgdir}/usr/bin/bluej"
  install -Dm755 "${srcdir}/bluej-module"  "${pkgdir}/usr/bin/bluej-module"

  # --- Desktop entry ---
  install -Dm644 "${srcdir}/bluej.desktop" \
    "${pkgdir}/usr/share/applications/bluej.desktop"

  # --- MIME type definition ---
  install -Dm644 "${srcdir}/bluej.xml" \
    "${pkgdir}/usr/share/mime/packages/bluej.xml"

  # --- Icon (hicolor theme) ---
  install -Dm644 "bluej-app/lib/images/bluej-icon-256.png" \
    "${pkgdir}/usr/share/icons/hicolor/256x256/apps/bluej.png"

  # --- Licenses ---
  install -dm755 "${pkgdir}/usr/share/licenses/${pkgname}"

  # bluej license
  install -Dm644 "bluej-app/LICENSE.txt" \
    "${pkgdir}/usr/share/licenses/${pkgname}/bluej_LICENSE"

  # OpenJDK legal notices (if present in this JDK version)
  if [[ -d "${srcdir}/jdk-21.0.12/legal" ]]; then
    cp -a "${srcdir}/jdk-21.0.12/legal" \
      "${pkgdir}/usr/share/licenses/${pkgname}/jdk-legal"
  fi

  # JavaFX legal notices (if present)
  if [[ -d "${srcdir}/javafx-sdk-21.0.12/legal" ]]; then
    cp -a "${srcdir}/javafx-sdk-21.0.12/legal" \
      "${pkgdir}/usr/share/licenses/${pkgname}/javafx-legal"
  fi
}
