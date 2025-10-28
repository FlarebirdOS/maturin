pkgname=(
    maturin
    python-maturin
)
pkgbase=maturin
pkgver=1.9.6
pkgrel=1
pkgdesc="Build and publish crates with pyo3, rust-cpython and cffi bindings"
arch=('x86_64')
url="https://github.com/PyO3/maturin"
license=('Apache-2.0 OR MIT')
makedepends=(
    'bzip2'
    'gcc-libs'
    'git'
    'glibc'
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-setuptools-rust'
    'python-wheel'
    'rust'
    'xz'
)
# Disable LTO until ring can be built with it:
# https://github.com/briansmith/ring/issues/1444
options=('!lto')
source=(git+ssh://git@github.com/PyO3/maturin.git#tag=v${pkgver})
sha256sums=(f3f9ead679a18a0a697a5ff5e33132bff33c7d6f37405134c917517e0d2dd281)

prepare() {
    cd ${pkgbase}

    cargo fetch --locked --target "$(rustc -vV | sed -n 's/host: //p')"
}

build() {
    cd ${pkgbase}

    MATURIN_SETUP_ARGS="--frozen" python3 -m build --wheel --no-isolation
}

package_maturin() {
    depends=(
        'bzip2'
        'gcc-libs'
        'glibc'
        'openssl'
        'rust'
        'xz'
    )

    cd ${pkgbase}

    python3 -m installer --destdir=${pkgdir} dist/*.whl

    rm -vr ${pkgdir}/usr/lib64
}

package_python-maturin() {
    pkgdesc+=" - Python bindings"
    depends=(
        "maturin=${pkgver}"
        'python'
    )

    cd ${pkgbase}

    python3 -m installer --destdir=${pkgdir} dist/*.whl

    rm -vr ${pkgdir}/usr/bin
}
