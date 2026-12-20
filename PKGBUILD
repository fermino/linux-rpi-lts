# Maintainer: Fermín Olaiz <fermin@olaiz.net>

# @todo replaces - what do we do with the 16k kernel?
# @todo depends

pkgbase=linux-rpi-lts
pkgname=(linux-rpi-lts linux-rpi-lts-headers)
_commit=16ae2649dcfadf9d81445b1177a3191efa3cb82e
_srcname="linux-$_commit"
pkgver=6.18.65
pkgrel=1
pkgdesc='LTS Linux (Raspberry Pi fork)'
arch=(aarch64)
url='https://www.raspberrypi.com/'
license=('GPL-2.0 WITH Linux-syscall-note')
makedepends=(
    bc
    dtc
    perl
    python
    zstd
)
options=(!debug !strip)
source=("https://github.com/raspberrypi/linux/archive/$_commit.tar.gz")
sha256sums=('2f33418d3bb302e770a3d1b9863e3ba2367b2e9303e21fdf08eb6b978465d497')

# Used throughout the build, to avoid repeating
export ARCH=arm64
if [[ "${CARCH}" != "aarch64" ]]; then
    export CROSS_COMPILE=aarch64-linux-gnu-
fi

prepare() {
    cd "$srcdir/$_srcname"

    make bcm2711_defconfig

    # Replace vendor localversion
    ./scripts/config --set-str CONFIG_LOCALVERSION "-$pkgrel-rpi-lts"

    # enable loading compressed firmware files which
    # is how they are packaged in linux-firmware
    scripts/config --enable CONFIG_FW_LOADER_COMPRESS
    scripts/config --enable CONFIG_FW_LOADER_COMPRESS_ZSTD

    # enable LSMs to match CONFIG_LSM below -- consistent with Arch Linux.
    # The vendor defconfig only builds landlock, so the other LSMs named in
    # CONFIG_LSM must be enabled explicitly or the kernel silently drops them.
    # lockdown is deliberately omitted: SECURITY_LOCKDOWN_LSM does
    # "select MODULE_SIG if MODULES", which would silently turn on module
    # signing (ephemeral build-time key) -- a bigger change than intended here.
    scripts/config --enable CONFIG_SECURITY_LANDLOCK
    scripts/config --enable CONFIG_SECURITY_YAMA
    scripts/config --enable CONFIG_BPF_LSM
    scripts/config --set-str CONFIG_LSM "landlock,yama,integrity,bpf"

    # align with x86_64
    scripts/config --enable CONFIG_TRANSPARENT_HUGEPAGE
    scripts/config --enable CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS
    scripts/config --enable CONFIG_HUGETLBFS
    scripts/config --enable CONFIG_ZSWAP_COMPRESSOR_DEFAULT_ZSTD
    scripts/config --set-str CONFIG_ZSWAP_COMPRESSOR_DEFAULT "zstd"
    scripts/config --enable CONFIG_MODULE_COMPRESS_ZSTD

    scripts/config --enable CONFIG_KSM

    # ntsync, for wine/proton
    scripts/config --module CONFIG_NTSYNC

    # kexec, only supported if using TF-A providing PSCI support
    scripts/config --enable CONFIG_KEXEC_FILE

    # built-in /proc/config.gz, matching Arch
    scripts/config --enable CONFIG_IKCONFIG
    scripts/config --enable CONFIG_IKCONFIG_PROC

    scripts/config --refresh
}

build() {
    cd "$srcdir/$_srcname"

    export KBUILD_BUILD_USER=$pkgbase
    export KBUILD_BUILD_HOST=archlinux
    export KBUILD_BUILD_TIMESTAMP="$(date -Ru${SOURCE_DATE_EPOCH:+d @$SOURCE_DATE_EPOCH})"
    make dtbs all modules
}

package_linux-rpi-lts() {
    depends=(
        coreutils
        initramfs
        kmod
    )
    optdepends=(
        "$pkgbase-headers: headers and scripts for building modules"
        'firmware-raspberrypi: WiFi and Bluetooth firmware for the on-board chips'
        'linux-firmware: firmware images needed for some devices'
        'scx-scheds: to use sched-ext schedulers'
        'trusted-firmware-a-rpi4: PSCI and kexec support on the Raspberry Pi 4'
        'wireless-regdb: to set the correct wireless channels of your country'
    )
    provides=(
        # RFC66: boot standardization and bootchain package
        # https://gitlab.archlinux.org/archlinux/rfcs/-/merge_requests/66
        kernel
        NTSYNC-MODULE
        WIREGUARD-MODULE
    )

    cd "$srcdir/$_srcname"
    local modulesdir="$pkgdir/usr/lib/modules/$(make -s kernelrelease)"

    echo "Installing boot image..."
    # systemd expects to find the kernel here to allow hibernation
    # https://github.com/systemd/systemd/commit/edda44605f06a41fb86b7ab8128dcf99161d2344
    # Also the location kernel-install (RFC66) picks the kernel up from.
    install -Dm644 "$(make -s image_name)" "$modulesdir/vmlinuz"

    # Used by mkinitcpio to name the kernel
    install -Dm644 <(echo "$pkgbase") "$modulesdir/pkgbase"

    # Modules: compress properly, strip debug symbols, suppress depmod
    echo "Installing modules..."
    ZSTD_CLEVEL=19 make modules_install \
        INSTALL_MOD_PATH="$pkgdir/usr" \
        INSTALL_MOD_STRIP=1 \
        DEPMOD=/doesnt/exist

    # remove build link
    rm "$modulesdir/build"

    # DTBs
    echo "Installing device tree binaries..."
    make dtbs_install \
        INSTALL_DTBS_PATH="$modulesdir/dtb"
}

package_linux-rpi-lts-headers() {
    pkgdesc="Headers and scripts for building modules for the $pkgdesc kernel"
    depends=(
        bc
        binutils
        glibc
        libelf
        libgcc
        openssl
        xxhash
        zlib
        zstd
    )
    provides=(LINUX-HEADERS)

    cd "$srcdir/$_srcname"
    local builddir="$pkgdir/usr/lib/modules/$(make -s kernelrelease)/build"

    echo "Installing build files..."
    install -Dt "$builddir" -m644 \
        .config \
        Makefile \
        Module.symvers \
        System.map \
        vmlinux
    #    localversion.* \ We're using CONFIG_LOCALVERSION
    #    version \ Not shipping it, never generated it
    install -Dt "$builddir/kernel" -m644 kernel/Makefile
    install -Dt "$builddir/arch/$ARCH" -m644 "arch/$ARCH/Makefile"
    cp -t "$builddir" -a scripts
    ln -srt "$builddir" "$builddir/scripts/gdb/vmlinux-gdb.py"

    echo "Installing headers..."
    cp -t "$builddir" -a include
    cp -t "$builddir/arch/$ARCH" -a "arch/$ARCH/include"
    install -Dt "$builddir/arch/$ARCH/kernel" -m644 "arch/$ARCH/kernel/asm-offsets.s"

    install -Dt "$builddir/drivers/md" -m644 drivers/md/*.h
    install -Dt "$builddir/net/mac80211" -m644 net/mac80211/*.h

    # https://bugs.archlinux.org/task/13146
    install -Dt "$builddir/drivers/media/i2c" -m644 drivers/media/i2c/msp3400-driver.h

    # https://bugs.archlinux.org/task/20402
    install -Dt "$builddir/drivers/media/usb/dvb-usb" -m644 drivers/media/usb/dvb-usb/*.h
    install -Dt "$builddir/drivers/media/dvb-frontends" -m644 drivers/media/dvb-frontends/*.h
    install -Dt "$builddir/drivers/media/tuners" -m644 drivers/media/tuners/*.h

    # https://bugs.archlinux.org/task/71392
    install -Dt "$builddir/drivers/iio/common/hid-sensors" -m644 drivers/iio/common/hid-sensors/*.h

    echo "Installing KConfig files..."
    find . -name 'Kconfig*' -exec install -Dm644 {} "$builddir/{}" \;

    # VDSO; supress build-id symlinks
    echo "Installing unstripped VDSO..."
    make vdso_install \
        INSTALL_MOD_PATH="$pkgdir/usr" \
        link=

    echo "Removing unneeded architectures..."
    find "$builddir"/arch -mindepth 1 -maxdepth 1 -type d -not -name "$ARCH" \
        -printf 'Removing %P\n' -exec rm -rf {} +

    echo "Removing documentation..."
    rm -r "$builddir/Documentation"

    echo "Removing broken symlinks..."
    find -L "$builddir" -type l -printf 'Removing %P\n' -delete

    echo "Removing loose objects..."
    find "$builddir" -type f -name '*.o' -printf 'Removing %P\n' -delete

    echo "Stripping build tools..."
    local file
    while read -rd '' file; do
        case "$(file -Sib "$file")" in
            application/x-sharedlib\;*)      # Libraries (.so)
                strip -v $STRIP_SHARED "$file" ;;
            application/x-archive\;*)        # Libraries (.a)
                strip -v $STRIP_STATIC "$file" ;;
            application/x-executable\;*)     # Binaries
                strip -v $STRIP_BINARIES "$file" ;;
            application/x-pie-executable\;*) # Relocatable binaries
                strip -v $STRIP_SHARED "$file" ;;
        esac
    done < <(find "$builddir" -type f -perm -u+x ! -name vmlinux -print0)

    echo "Stripping vmlinux..."
    "${CROSS_COMPILE}strip" -v $STRIP_STATIC "$builddir/vmlinux"

    echo "Adding symlink..."
    mkdir -p "$pkgdir/usr/src"
    ln -sr "$builddir" "$pkgdir/usr/src/$pkgbase"
}
