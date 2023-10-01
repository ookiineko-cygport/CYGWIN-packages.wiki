To use the packages (PKGBUILDs) provided by this repository, `pacman` is required.

So here are the instructions how you can build and install it from source for your existing Cygwin installation.

**NOTE: You only need to do this once for each Cygwin installation.**

### 1.Build & install the initial pacman

install the depended packages: bash-completion-devel, asciidoc, libgpgme-devel, libarchive-devel, libssl-devel, liblzo2-devel, liblzma-devel, liblz4-devel, libxml2-devel, libbcrypt-devel, libcurl-devel, libnghttp2-devel, libidn2-devel, libssh2-devel, libgsasl-devel, libpsl-devel, openldap-devel, libzstd-devel, libbrotli-devel

````shell
$ cd ~
$ git clone --depth=1 https://github.com/ookiineko-cygport/cygwin-pacman.git && cd cygwin-pacman  # clone repository
$ LDFLAGS=" -static-libgcc" meson build-x86_64 \
    --buildtype=plain \
    --prefix=/usr \
    --sysconfdir=/etc \
    --localstatedir=/var \
    --default-library=static \
    -Dbuildstatic=true \
    -Ddoc=disabled \
    -Ddoxygen=disabled \
    -Dgpgme=enabled \
    -Dcurl=enabled \
    -Duse-git-version=false \
    -Dpkg-ext=.pkg.tar.xz \
    -Dscriptlet-shell=/usr/bin/bash  # configure
$ meson compile -j $(nproc) -C build-x86_64  # build
$ meson test -C build-x86_64  # run tests
$ DESTDIR=/// meson install -C build-x86_64  # if all tests are passed, install it
````

### 2.Bootstrap pacman

Use the initial pacman to build & install itself. This will allow us to build other packages like `pacman-contrib`.

````shell
$ cd ~
$ git clone --depth=1 https://github.com/ookiineko-cygport/CYGWIN-packages.git && cd CYGWIN-packages  # clone repository
$ cd pacman  # enter the package directory for pacman
$ makepkg -sCLf  # build the package
$ pacman --overwrite="*" -U ./pacman-*-x86_64.pkg.tar.xz  # if all tests are passed, install it
````

You are now able to build & install newer version of pacman via itself (if exists; and `setup-*.exe` or manual installs are no longer needed).