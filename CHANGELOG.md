1.90 (2026-12-11)
================

 * machines/MNT * with i.MX8MP Module.conf: u-boot 2026-11-20
 * bin/reform-flash-bootloader:
    - allow to leave a "hole" for mbr or gpt
    - allow writing to regular files (disk images) as non-root user
    - allow flashing on machines without /proc/device-tree/model if --machine
    - check for jq
 * add machines/MNT Pocket Reform with BPI-CM6 K1 Module.conf
 * remove reform-handbook and pocket-reform-handbook
 * gnome schemas: restore overview-on-startup, as current behavior is buggy
 * add imx_lcdif to initramfs
 * remove legacy asound.state
 * initramfs-tools/hooks/reform: add qcs8550 firmware files
 * Quasar 8550:
    - initramfs-tools/hooks/reform: add firmware files
    - add ALSA UCM profiles for next/pocket (TL) and classic reform (WM)
 * bin/reform-check:
    - output the diff with colors
    - check if KWIN_FORCE_SW_CURSOR and PAN_MESA_DEBUG are set
    - warning about missing reform2_lpc on Pocket Reform
    - read battery percentage when sysctl firmware is outdated
    - record problematic u-boot versions 2026-01-28 and older
    - don't warn about missing qcacld on imx8m+ if kernel is 7.3 or newer
 * schemas/20_reform.gschema.override: Remove xwayland-native-scaling from
   experimental-features in org.gnome.mutter:GNOME
 * reform-hw-setup: get rid of init_qca9377_wifi
 * modprobe.d: allow ath10k_sdio driver for imx8mp wifi
 * machines/MNT * with i.MX8MP Module.conf: update bootargs with value from
   uboot console=ttymxc1,115200
 * machines/MNT * with RCORE RK3588 Module.conf: bump u-boot to 2026-08-19
 * flash-kernel/ubootenv.d/00reform2_ubootenv: bump dtb and initrd offsets

1.89 (2026-09-15)
=================

 * bin/reform-hw-setup: run amixer commands after ethernet phy reset so that
   failing amixer commands do not affect networking
 * bin/reform-flash-bootloader: improve --verbose and --dry-run output
 * bin/reform-emmc-bootstrap:
    - fix operation without a chroot
    - use usr/lib/modules/*-mnt-reform-arm64/vmlinuz for kernel 7.2 and later
    - only re-download packages shipping vmlinuz in /boot and dpkg-reconfigure
      linux-image-*-mnt-reform-arm64
    - run reform-boot-config with --no-copy-old-boot and --force
 * bin/reform-check:
    - bootloader checks are done without network using /boot/flash.bin
    - extend checks for qcacld2 dkms driver packages
 * bin/reform-flash-bootloader:
    - don't write data if the requested bytes are already present on the target
    - non-zero exit if the bootloader size is not a multiple of 512 bytes
    - add --check option to check if bootloader is up-to-date
 * audio/ucm2.conf.d/rk3588-tlv320ai/HiFi.conf: ensure mono output

1.88 (2026-08-01)
=================

 * schemas/20_reform.gschema.override: Re-enable middle-mouse-button paste
 * bin/reform-check:
    - print Pocket Reform panel version
    - move render access checks to distro backends
    - print barebox version
    - check for the presence of keyboard and sysctl usb devices
    - only check for mnt_sc on pocket reform
    - check for presence of kernel/drivers/firmware/mnt-sc.ko
 * power-daemon:
    - high and low states
    - charge threshold
    - nvme power state sketch
 * initramfs-tools/reform.conf: include mnt-sc and panel-mnt-pocket-reform as
   mandatory modules/drivers
 * reform-hw-setup: wait for dwmac_meson8b to be unloadable before rmmod


1.87 (2026-05-05)
=================

 * machines/* with BPI-CM4 Module.conf: bump u-boot to 2026-04-09
 * machines:
    - add MNT {Pocket Reform,Reform Next} with QUASAR QCS6490 Module
    - add MNT {Pocket Reform,Reform Next} with QUASAR QCS8550 Module
    - rename MNT Desktop Reform to MNT Station
 * bin/reform-display-config: set $U_BOOT_FDT_DIR for u-boot-menu
 * bin/reform-check:
    - support for Arch Linux
    - introduce distro backends for distro-specific checks
    - check for /dev/dri/renderD128 and /sys/kernel/debug/devices_deferred
    - check if extlinux.conf contains fdt entries
    - suggest to run with --offline if "fwupdtool refresh" failed
    - only run 'fwupdmgr search' and curl with --offline was not passed
    - do not check for invalid content of /proc/device-tree/model
    - set spi number for lpc firmware and BAT0 link target check on QUASAR
 * initramfs-tools/hooks/reform: add firmware required for QUASAR
 * initramfs-tools/hooks/reform_set_root: allow removal of flash-kernel
 * initramfs-tools/reform.conf: add modules required for QUASAR
 * kernel-install/91-reform-bootaa64.install: create
   /boot/EFI/BOOT/BOOTAA64.EFI symlink
 * kernel-install/59-reform-ukiconf.install: create temporary
   /run/kernel/uki.conf with DeviceTreeAuto with all our dtbs

1.86 (2026-03-25)
=================

 * lpc/reform2_lpc.c:
    - add apiv3 support with checksumming
    - filter some noise when fully charged on AC
 * bin/reform-rescue-shell: add --root and --boot options
 * bin/reform-hw-setup: print an error if mdio_mux_meson_g12a is not a module
 * kernel/zz-reform-tools: respect /etc/flash-kernel/machine
 * bin/reform-check: also check for the presence of mdio-mux-meson-g12a.ko

1.85 (2026-02-20)
=================

 * rename reform-flash-uboot to reform-flash-bootloader
 * add pcie_aspm=off to kernel cmdline
 * reform-wallpaper.py: handle additional monitors being added or removed
 * bin/reform-rescue-shell:
    - only copy (and restore) /etc/resolv.conf if it exists
    - make sure SSD is not in use by getting exclusive write lock
    - use part types instead of number of partitions as heuristic
    - replace running lsblk in a loop with 'parted --script --json'
 * bin/reform-check: support encrypted eMMC
 * bin/reform-emmc-bootstrap: refactor using reform-rescue-shell
 * bin/reform-flash-rescue: allow emmc being in use before calling
   reform-flash-bootloader
 * bin/reform-boot-config:
    - replace lsblk with 'cryptsetup isLuks'
    - run lsblk --properties-by=blkid to force it to read directly from disk
 * bin/reform-setup-encrypted-disk: run 'udevadm settle' before calling lsblk

1.84 (2026-01-28)
=================

 * machines:
    - RK3588, A311D, imx8m+: Upgrade to U-boot 2026-01-28
    - Add MNT Deskto Reform with RCORE RK3588 Module
    - Remove clk_ignore_unused and fbcon=rotate:3
 * add bin/reform-rescue-shell
 * add kernel/zz-reform-bootspec to write out /boot/loader/entries/*.conf
   bootspec files (Type #1) for barebox
 * bin/reform-emmc-bootstrap:
    - dereference /etc/resolv.conf when copying
    - run parted with --script to prevent user interaction
 * bin/reform-flash-rescue:
    - flash u-boot after the image was written
    - flash u-boot on platforms without boot0 if reform-system-any got flashed
 * bin/reform-flash-uboot:
    - do not compare checksums of custom image but only of /boot/flash.bin
    - error out if sha1sum mismatches
    - fix sha1sum check
    - make sure that u-boot binary has a size that is a multiple of 512 bytes
    - only warn about 2026-01-11 upgrade on rk3588 and a311d without --zero
    - remove temporary u-boot blob in exit trap with -f to ignore errors
    - respect FLASHBIN_OFFSET of a311d u-boot when comparing checksums
 * bin/reform-setup-encrypted-disk:
    - check for vgchange instead of lvchange
    - let rsync ignore partial transfer due to vanished source files
 * examples/keyboard_rainbow.py:
    - take exact LED position into account
    - draw slightly slanted rainbow
    - compute colors instead of hardcoding them

1.83 (2026-01-12)
=================

 * Add support for QUASAR QCS6490 and QCS8550
 * machines:
    - LS1028A: update to 2025-12-24 with new offset at 1048576
    - RK3588, A311D, i.mx8mq, i.mx8m+: update to 2026-01-11 with 512 byte
      alignment
 * Add plymouth.ignore-serial-consoles to bootargs
 * audio/ucm2.conf.d: enable microphone in profile for rk3588 pocket/next
 * bin/{pocket-,}reform-handbook: make handbook package optional by printing an
   error if it's not installed
 * bin/reform-chat: allow to specify a nickname
 * bin/reform-check:
    - apt-get indextargets can output multiple entries for the reform
      repository: one for each configured architecture
    - check for leftovers of reform-setup-wizard:
      /etc/profile.d/reform-setup.sh
    - check if reform-branding is installed
    - check if /sys/class/power_supply/BAT0 exists and has the right symlink
    - emmc-bootstrap},libexec/reform-tools/reform-power-daemon: run jq with
      --raw-output to prevent extra quotes from being added to string output
    - fix missing double quote in suggested 00reform2_tuigreet_loglevel
    - lpc firmware check also works on pocket reform
    - LS1028A also uses /sys/bus/spi/drivers/reform2_lpc/spi0.0
    - parse the new u-boot version format
    - print a warning if 'single' is in the kernel cmdline
    - print error if dtb is zero bytes long
    - print reason why header packages are needed
    - remove redundant text on imx8mq
    - test /boot/boot.scr for syntax errors if shellcheck is installed
    - warn if header files do not exist in
      /usr/lib/modules/$(uname -r)/build/include
 * bin/reform-flash-uboot:
    - add --dry-run
    - add --verbose
    - allow a dot in the machine name (i.mx8m+ has one)
    - also abort flashing if u-boot would override GUID partition table (like
      a311d u-boot does because it starts at 512 bytes)
    - clarify error message when trying to write u-boot for a platform that
      cannot boot from sd-card to an sd-card
    - prefix messages with I: and E:
    - verify what got written using cmp and sha1sum
    - only write as many zeroes as u-boot is large
    - warn that u-boot >= 2026-01-11 prefers nvme over emmc
 * libexec/reform-tools/reform-power-daemon:
    - test if hid device exists before redirecting into it
    - silence grep output
 * etc/profile.d:
    - export variables instead of just setting them
    - scripts are sourced and do not need to have execute permissions
 * kernel/zz-reform-tools:
    - fail if dtb required for the running machine was not found
    - respect /usr/lib/modules/$version/dtb as the new default for dtbs
    - Run find with -H because /usr/lib/linux-image-$version might be a symlink
 * examples/keyboard_rainbow.py:
    - make setproctitle optional
    - print error messages when device cannot be opened for writing
    - use /dev/input/by-id/*-hidraw symlinks to discover correct hidraw device
 * Makefile: install /etc/profile.d/reform-mali.sh
 * Stop installing /usr/share/xdg-terminal-exec/sway-xdg-terminals.list
 * Add .gitignore
 * Add .mailmap

1.82 (2025-11-18)
=================

 * add reform-power-daemon
 * add monobar plymouth theme
 * etc/profile.d/reform-mali.sh: set PAN_MESA_DEBUG=gl3

1.81 (2025-11-04)
=================

 * add reform-waybar-icon-wedge
 * modernize reform-tray.py
 * add xdg-terminal-exec/sway-xdg-terminals.list
 * bin/reform-hw-setup: remove rk3588 ethernet hack
 * bin/reform-flash-uboot: better error message if /boot/flash.bin does not
   exist
 * machines/MNT * with RCORE RK3588 Module.conf: update to u-boot 2025-11-04

1.80 (2025-11-03)
=================

 * bin/reform-flash-rescue:
    - regenerate filesystem UUIDs
    - only run reform-flash-uboot if u-boot is written to the boot0 partition
 * bin/reform-check:
    - indicate whether the space that would've been occupied by u-boot is all
      zeroes
    - test if cpu features are missing on RK3588
 * bin/reform-setup-encrypted-disk: run rsync with --no-inc-recursive to have a
   useful progress meter
 * bin/reform-flash-uboot:
    - add --zero option to delete u-boot
    - add --machine option to override the contents of /proc/device-tree/model
 * revert pipewire{-pulse,} systemd service and socket override
 * schemas/20_reform.gschema.override:
    - move screen-brightness-{up,down} from to org.gnome.shell.keybindings
    - fix altgr for gnome
    - select useful default apps for the gnome dock
    - don't attach modal windows
 * lpc/reform2_lpc.c: pad with zeroes
 * add examples/keyboard_rainbow.py

1.79 (2025-09-25)
=================

 * bin/reform-check:
    - /boot can be on emmc or sd-card even if u-boot cannot
    - also warn about outdated u-boot on platforms where updating it is not
      without risk
    - when checking u-boot version, respect DEV_MMC_BOOT0 setting
    - retrieve latest pocket reform system controller firmware version
    - print installed u-boot version and latest u-boot version if it differs
    - print version of classic reform lpc firmware
 * reform-mcu-tool:
    - add list --json for stable JSON output
    - add support for MNT Reform Next system controller
 * reform2_lpc:
    - don't report EBUSY on clipped values; allow reporting negative current
    - negate dis/charging current sign
 * initramfs-tools/hooks/reform-plymouth:
    - copy Inter-Medium font into ramdisk
    - do not act if plymouth-set-default-theme is not available
 * add pipewire{-pulse,} systemd service and socket override
 * wireplumber: lower hdmi audio priority
 * /etc/profile.d/reform-kwin.sh: KWIN_FORCE_SW_CURSOR=1

1.78 (2025-08-30)
=================

 * reform-mcu-tool:
    - handle non-root better
    - drop leftover debug print
    - handle usb1 missing better
    - send errors to stderr
 * bin/reform-check:
    - fix copypaste error HAVE_BOOTSCR=yes -> HAVE_EXTLINUX=yes
    - remove errornous .conf suffix in comparison
 * bin/reform-hw-setup: select soundcard by name, not by number
 * bin/reform-setup-encrypted-disk: disallow empty passphrase
 * Add reform-y2k plymouth theme based on the two-step module
 * bin/reform-flash-rescue: add --force argument for unattended operation

1.77 (2025-08-27)
=================

 * bin/reform-mcu-tool: read Version from DS20 quirk data
 * bin/reform-check:
    - demote missing depends from 'W:' to 'I:'
    - print version of the system image that the system was installed from
    - try to infer how the system was booted
    - add additional platforms on which /etc/flash-kernel/machine is not needed
    - suggest to remove reform-qcacld2 if not on the i.mx8m+
    - print version of system controller and keyboard firmware on the pocket
    - reform-help was never removed from /etc/skel/profile
 * bin/reform-hw-setup: select soundcard by name, not by number
 * reform2_lpc.c: switch from of_node to fwnode in 6.17 or later

1.76 (2025-07-19)
=================

 * disable gnome fractional scaling by default
 * ucm2 profiles:
    - fix alsa ucm2 profile paths
    - main speaker switch needs to be on for headphones
 * bin/reform-check:
    - move 'apt-cache policy' calls to the end as they do not work with
      --offline
    - check for the correct contents of
      /etc/flash-kernel/ubootenv.d/00reform2_tuigreet_loglevel

1.75 (2025-07-01)
=================

 * add alsa ucm2 profile for rk3588 pocket reform and next
 * lpc: use correct kernel api for poweroff
 * add bin/pocket-reform-handbook

1.74 (2025-06-12)
=================

 * no longer set loglevel=3 now that tuigreet is no longer the default
 * lpc:
    - bump speed by 10x
    - simplify error handling
    - add uart command support
    - detect api version
    - clamp gauge to 6%-100% to prevent upower actions

1.73 (2025-05-28)
=================

 * kernel/zz-reform-tools: always print something to STDERR
 * bin/reform-hw-setup: Fix gpioset in LS1028a section
 * bin/reform-check:
    - fix --mirror auto-detection
    - add support for trixie
    - diff gsettings configuration
 * reform-help: exchange wayfire for GNOME
 * new background image mnt-reform-next-y2k.jpg
 * gnome and gdm customization via gschema overrides and dconf
 * u-boot-menu/reform.conf: disable u-boot-menu selection

1.72 (2025-05-07)
=================

 * machines/MNT * with RCORE RK3588 Module.conf: update to u-boot 2025-05-06
 * machines: add file for reform2 rk3588 variant with dsi display
 * bin/reform-check: use apt-cache instead of dpkg-query
 * bin/reform-hw-setup & initramfs-tools/hooks/reform:
   add MNT Reform 2 with RCORE-DSI RK3588 Module

1.71 (2025-04-11)
=================

 * `bin/reform-boot-config`:
    - use `lsblk` to check whether partition is a LUKS device
    - check whether block device exists before mounting
    - print what is still mounted on `/boot`
    - print the name of the platform instead of calling everything 'MNT Reform'
    - use old fstab entry to decide where the old `/boot` was mounted from
      instead of `findmnt` output
    - add `--no-copy-old-boot` switch for `reform-flash-rescue`
 * `bin/reform-check`:
    - check meta-packages instead of carrying a long list of dependencies
    - small cosmetic fixes
 * `bin/reform-flash-rescue`:
    - use `--keyring` and `--fingerprint` for `bmaptool` when copying from
      reform.debian.net
    - add `--mirror` argument
 * `bin/reform-emmc-bootstrap`: use `lsblk` to check whether partition is a
    LUKS device

1.70 (2025-04-05)
=================

 * `bin/reform-boot-config`:
    - set `EMMC` variable default to `false`
    - create a partition table on the device with future `/boot` if partition
      does not exist yet
    - if `/boot` is still mounted somewhere, output what the mountpoint is
    - do not suggest to reboot if the current system is running from SD-card
      and configured `/boot` on `eMMC`
    - explain what the script is not able to do and refer to
      `reform-emmc-bootstrap`
    - try to open a LUKS device if there are no partitions on the SSD
    - more annotations whether a device is the SD-card or eMMC
    - print extra warning for imx8mq
    - make `lsblk` failures non-fatal (ignore if the block device does not
      exist)
 * `bin/reform-check`:
    - do not print version of `linux-image-mnt-reform-arm64` if it is not
      installed
    - print an error if `linux-image-mnt-reform-arm64` and/or
      `linux-headers-mnt-reform-arm64` are not installed
    - print an error if `reform-qcacld2` is not installed with the mntre.com
      mirror or installed with the reform.debian.net mirror
    - explain what the effect of `reform2_lpc` not being loaded is
    - suggest fixing an outdated line in `~/.profile` which attempts to cat
      `/etc/reform-root-help` or `/etc/reform-help`
 * `bin/reform-emmc-bootstrap`:
    - error out if root partition does not have `/dev`, `/sys` or `/proc`
    - print out where the root filesystem was assumed to be located
 * `bin/reform-setup-encrypted-disk`: add device short-hands `sd`, `ssd`,
   `emmc` and `usb`
 * `bin/reform-setup-encrypted-nvme`: print migration to
   `reform-setup-encrypted-disk` in all cases
 * `lpc/reform2_lpc.c`: provide `POWER_SUPPLY_PROP_PRESENT` with a constant
    value of `1`
 * `bin/reform-help`: add `reform-migrate`, `reform-flash-uboot`,
    `reform-emmc-bootstrap` and `reform-flash-rescue`

1.69 (2025-03-10)
=================

 * Add SPDX license information
 * Add `README.md`
 * move all tools from `/usr/sbin` to `/usr/bin`
 * rename `reform-setup-encrypted-nvme` -> `reform-setup-encrypted-disk`
 * `bin/reform-setup-encrypted-disk`:
    - allow setting up eMMC or SD-card with LUKS
    - `-h` does not take arguments
    - move superuser check above check for installed commands
    - support `EMMC_USE=warn`
 * `bin/reform-migrate`:
    - device agnostic `--help` output
    - use getopts for command line parsing
    - support `EMMC_USE=warn`
 * `bin/reform-boot-config`:
    - device agnostic `--help` output
    - support `EMMC_USE=warn`
 * `bin/reform-flash-uboot`:
    - new `--image` option for custom flash.bin
    - device agnostic `--help` output
    - proper cli parsing with getopts
    - allow flashing to devices other than SD or eMMC
 * `bin/reform-emmc-bootstrap`:
    - print unknown option for any option other than --help
    - expect rootfs mountpoint to be `/dev/reformvg/root` instead of
      `/dev/mapper/reformvg-root`
    - do not attempt re-mounting root partition if it's already mounted as `/`
    - check if partition is in use before mounting it
    - `/dev/sda` partitions are `sda1` and `sda2` and not `sdap1` and `sdap2`
    - do not run `reform-flash-uboot` with `--force`
    - create a second partition on eMMC as expected by `reform-check`
 * `bin/reform-check`:
    - replace `ntp`,`ntpdate` with `ntpsec`,`ntpsec-ntpdate`
    - add `--offline` switch
 * `bin/reform-display-config`:
    - drop workaround for #1091979 in favour of patching u-boot-menu
 * `bin/reform-flash-rescue`:
    - support `EMMC_USE=warn`
 * `machines/MNT Reform 2.conf`: add cryptomgr.notests loglevel=3
 * `machines/MNT * with BPI-CM4 Module.conf`: set EMMC_USE=warn
 * `Makefile`:
    - install man pages
    - install systemd service files

1.68 (2025-02-18)
=================

 * bin/reform-check: make output more verbose
 * lpc/reform2_lpc.c: support linux 6.13
 * sbin/reform-setup-encrypted-nvme: fix manually passing path to /dev/nvme0n1

1.67 (2025-02-12)
=================

 * run `lsblk` with `--nodeps` where appropriate
 * `machines/MNT Pocket Reform with RCORE RK3588 Module.conf`: update
   `BOOTARGS` with `fbcon=font:TER16x32`
 * `sbin/reform-boot-config`:
    - delete the contents of the old `/boot`
    - add `--force` option to proceed without user interaction
 * `sbin/reform-setup-encrypted-nvme`: add `--force` option to run
   `reform-migrate` and put `/boot` on eMMC if allowed
 * `sbin/reform-display-config`: always write out
   `/etc/u-boot-menu/conf.d/reform.conf`
 * `bin/reform-check`:
    - be more verbose in error messages
    - make sure that `/etc/u-boot-menu/conf.d/reform.conf` exists with the
      right contents

1.66 (2025-02-03)
=================

  * Replace remaining uses of blkid by lsblk.
    Thanks to Chris Hofstaedtler <zeha@debian.org>
  * machines/* with i.MX8MP Module.conf: update to u-boot 2025-01-12
  * Makefile: install files in /usr/sbin with 755
  * sbin/reform-emmc-bootstrap: only run reform-flash-uboot
    if EMMC_BOOT != false
  * sbin/reform-emmc-bootstrap:
     - allow execution when actual root is on nvme
     - ensure emmc is not being used

1.65 (2025-01-11)
=================

   * machines/* with BPI-CM4 Module.conf: update u-boot to 2024-12-23
   * add reform-emmc-bootstrap
   * sbin/reform-flash-uboot:
      - restore support for --offline switch
      - instead of finding the end of the first free space, find the beginning
        of the first partition
      - add --force
   * sbin/reform-boot-config:
      - reset MOUNTROOT after umounting, so that the right partition gets
        mounted afterward
      - make sure that OLDMOUNTBOOT actually is a mount point as a sanity check
      - run mountpoint with --quiet
      - do not update, but create the initramfs
   * sbin/reform-setup-encrypted-nvme: fix incorrectly placed double quote
   * install usr/lib/sddm/sddm.conf.d/10-wayland.conf to make sddm use wayland
     by default instead of Xorg
   * add x-initrd.attach to /etc/crypttab
   * move 99-reform.rules -> 99-reform-audio.rules
   * imx8mq: replace writing 'enabled' to /sys path in reform-hw-setup and
     reform-standby by udev rule
   * Makefile:
      - let help2man error out in case of problems
      - expect all tools to start with reform- prefix
   * reform-mcu-tool: allow USBErrorPipe on reset

1.64 (2024-12-06)
=================

   * add Makefile
   * add CHANGELOG.md
   * sbin/reform-flash-uboot: do not download anything if flash.bin is
     up-to-date
   * bin/reform-check:
      - synchronize with reform-system-image:mkimage.sh
      - warn about reform-qcacld2 on bookworm
      - improve modprobe.d/reform.conf wording
   * bin/reform-compstat: use read_time instead of read_bytes to determine disk
     activity percent
   * make everything shellcheck-clean
   * reform-flash-uboot: require using shorthands
   * add dracut/20-pocket-reform.conf
   * reform2_lpc: add backlight support for pocket reform display v2
   * reform2_lpc: convert camelCase to conform to kernel coding style

1.63 (2024-11-20)
=================

   * kernel/zz-reform-tools: turn error messages into warnings, they are not
     fatal
   * machines/* with RCORE RK3588 Module.conf: set EMMC_BOOT=warn
   * sbin/reform-flash-uboot: add support for rk3588 eMMC which is not using the
     boot0 partition for u-boot
   * bin/reform-compstat:
      - add copyright header
      - add --percpu
      - use four six-per-em space U+2006 characters to create an empty box
      - let 98% CPU utilization already print the full bar
   * Add reform-mcu-tool

1.62 (2024-11-18)
=================

   * lpc/reform2_lpc.c: fixup ifdef

1.61 (2024-11-14)
=================

   * sbin/reform-hw-setup: print error if gpiod is too old
   * new script: reform-handbook
   * machines/* with RCORE RK3588 Module.conf: update u-boot to 2024-11-13b
   * machines/* with i.MX8MP Module.conf: update u-boot to 2024-11-14
   * lpc/reform2_lpc.c: add abs_diff implementation for linux (<< 6.6)

1.60 (2024-11-06)
=================

   * machines: make EMMC_BOOT a tri-state option
   * move MNT icon font to reform-branding package
   * Add postinst script to set font on upgrade
   * Do not set hardcoded terminal font

1.59 (2024-10-30)
=================

   * debian/reform-tools.postinst: do not remove the world-readable bit from
     files in /etc/skel. The bash package also installs files into /etc/skel
     with mode 644

1.58 (2024-10-30)
=================

   * bin/reform-check: add more checks for wrong permissions in /etc
   * Revert "initramfs: Load font early on Pocket Reform"
   * Clean up old /etc/modprobe.d/reform.conf conffile

1.57 (2024-10-29)
=================

   * fix permission 666 -> 644 for reform apt sources.list files
   * machines/* with RCORE RK3588 Module.conf: set EMMC_USE=true because even
     when u-boot was borked, rk3588 will prefer u-boot from sd-card if present
   * bin/reform-check: check for wrong permissions of apt sources.list
   * sbin/reform-{boot-config,migrate}: check if $BOOTPART exists before
     starting to operate

1.56 (2024-10-24)
=================

   * reform-hw-setup: add eth reset workaround and audio setup for rk3588

1.55 (2024-10-11)
=================

   * reform2_lpc: Run through clang-format using the Linux config
   * reform2_lpc: Set battery technology to Unknown
   * reform2_lpc: Detect battery reading glitches
   * reformat shell scripts with shfmt
   * machines/*RK3588 Module.conf: update to 2024-10-11b

1.54 (2024-10-08)
=================

   * bump rk3588 u-boot to 2024-10-08
   * add missing dependency of reform-wallpaper as Recommends
   * initramfs: Load font early on Pocket Reform
   * reform-hw-setup: fixup a311d ethernet re-probing

1.53 (2024-09-06)
=================

   * sbin/reform-flash-uboot: fix functionality that running without arguments
     just updates /boot/flash.bin
   * kernel/zz-reform-tools:
      - make sure /usr/lib/linux-image-* exists
      - print error if there was no dtb found
      - print warning for irregular dtb paths
   * install /usr/share/glib-2.0/schemas/20_reform.gschema.override setting the
     default theme and font
   * add libexec/reform-tools/reform-wallpaper.py

1.52 (2024-08-22)
=================

   * sbin/reform-hw-setup: do not run init_qca9377_wifi if qcacld2 is already
     loaded
   * sbin/reform-hw-setup: run insmod with -f or otherwise it will fail with
     'Invalid module format' even if the version is correct

1.51 (2024-08-22)
=================

   * kernel/zz-reform-tools: fix variable name mode -> action
   * sbin/reform-hw-setup: make init_qca9377_wifi failing non-fatal

1.50 (2024-08-22)
=================

   * Add Recommends on bmap-tools
   * machines/MNT * with RCORE RK3588 Module.conf: bump u-boot version
   * add /usr/share/kernel/postinst.d/zz-reform-tools
   * sbin/reform-flash-uboot (Thanks to deianara)
      - fix typo MMC_BOOT -> EMMC_BOOT.
      - run parted with --script.
   * sbin/reform-display-config: support for u-boot-menu
   * sbin/reform-hw-setup:
      - run with set -e
      - prefix messages with type indicator
      - add support for pocket reform and reform next with rk3588
   * sbin/reform-hw-setup: Change how the qcacld2 driver is loaded. Try to load
     exact match otherwise try every other available option

1.49 (2024-08-09)
=================

   * initramfs-tools/hooks/reform: add rk3588 for next and pocket
   * add machines/MNT Pocket Reform with RCORE RK3588 Module.conf
   * reform-check: stop warning about missing policykit-1
   * reform-check: stop warning about missing /etc/modprobe.d/reform.conf

1.48 (2024-08-07)
=================

   * sbin/reform-flash-uboot: allow flashing to emmc on platforms with
     SD_BOOT set to false
   * disallow flashing u-boot to emmc on i.MX8MP to avoid accidentally
     soft-bricking it
   * The u-boot offset for i.MX8MP is zero bytes
   * remove reform-synaptic
   * add .gitlab-ci.yml

1.47 (2024-08-02)
=================

   * stop shipping files in /etc
   * move modprobe.d/reform.conf from /etc to /usr/lib
   * bin/reform-check:
      - fix deprecated kernel detection
      - respect xz-compressed dkms kernel modules
   * add machine/*.conf files for RCORE RK3588

1.46 (2024-08-01)
=================

   * add --help output and man pages for all tools
   * replace Iosevka Term font with JetBrains Mono Regular
   * Stop shipping the following files:
      - /etc/reform-help
      - /etc/reform-desktop-help
      - /etc/reform-root-help
      - /sbin/reform-init
      - /usr/bin/reform-desktop-help
   * machines/MNT Reform 2.conf: update to u-boot 2024-07-19
   * machines/MNT * with BPI-CM4 Module.conf: u-boot 2024-08-01 (nvme support)
   * instead of explicitly running foot, run x-terminal-emulator which defaults
     to foot in the system images. Change the default terminal by running
         $ sudo update-alternatives --config x-terminal-emulator
   * bin/reform-check:
      - download uboot with dtbpath prefix
      - do not fail script if u-boot cannot be downloaded
      - allow --mirror=reform.debian.net
      - fix FLASHBIN_OFFSET computation
      - update package list
   * bin/reform-compstat: format with black
   * bin/reform-help: point out that reform-display-config is only for imx8mq
   * sbin/reform-flash-rescue
      - use bmaptool if available
      - resize root partition to fill remaining space on emmc
   * sbin/reform-boot-config: do not offer unmounting /boot twice
   * flash-kernel: put markers around preboot.d and ubootenv.d snippets
   * only inform about the dip-switch position on imx8mq
   * systemd/*.service: add Documentation field
   * add "sudo" to root commands in reform-help
   * Rename battery under /sys from 8xlifepo4 to BAT0

1.45 (2024-06-30)
=================

   * reform-hw-setup: a311d: rebind wifi sdio after booting to make sure it
     works
   * a311d: disable wifi powersaving to make wifi more reliable
   * sbin/reform-boot-config: add missing space
   * place default-wifi-powersave-off.conf into /usr/lib/NetworkManager/conf.d/
   * machines/*.conf: update u-boot tags and hashes for reform with imx8mq,
     a311d and ls1028a
   * sbin/reform-flash-uboot: download flash.bin by dtb basename

1.44 (2024-06-10)
=================

   * imx8mp: add missing initramfs drivers; fixes display, pcie and usb in
     initramfs
   * sbin/reform-setup-encrypted-nvme: make /boot on eMMC the default for
     reform-boot-config
   * sbin/reform-boot-config: allow interactive umount
   * initramfs-tools/scripts/reform: run 'dmesg -n 7' in the initramfs on
     ls1028 as workaround for dwc3 unreliability
   * sbin/reform-setup-encrypted-nvme: if reform-boot-config fails, print steps
     how to re-run it

1.43 (2024-06-03)
=================

   * reform-check: adjustments for new kernel flavour mnt-reform-arm64 in 6.8
   * machines: on imx8mp, mmc is mmcblk2 and sd is mmcblk0
   * sbin/reform-hw-setup: adjust for different /sys path in linux 6.8
   * sbin/reform-hw-setup: add loglevel=7 workaround for dwc3 module on ls1028a

1.42 (2024-05-07)
=================

   * reform-setup-cleanup.sh and reform-setup-sway-config are now shipped by
     reform-setup-wizard
   * imx8mp machines: add u-boot sha1 and tag
   * machines: add BOOTARGS
   * reform-check: check for abnormalities in kernel cmdline

1.41 (2024-05-06)
=================

   * etc/profile.d/reform.sh: remove harmful QT_QPA_PLATFORM=wayland and
     outdated ETNA_MESA_DEBUG=nir

1.40 (2024-04-17)
=================

   * wayfire: allow brightness ctrl also by super+f1/f2

1.39 (2024-04-16)
=================

   * sbin/reform-flash-uboot: fixup MMCDEV -> DEV_MMC
   * bin/reform-check: print additional information about the current system
   * machines/*: introduce SD_BOOT which is false on i.MX8MP
   * reform-hw-setup: add loader for qca9377 wifi on imx8mp platforms
   * firefox syspref.js: remove ads on new tab page
   * modprobe: block ath10k_sdio for imx8mp
   * reform-tray: include reform-help in reform-desktop-help
   * reform-hw-setup: add audio init for pocket reform

1.38 (2024-03-24)
=================

   * libexec/reform-tools/reform-tray.py: make GUI utilities optional
   * bin/reform-check: more reform2_lpc.ko and linux-headers package check
   * sway+wayfire: properly rotate and scale the pocket reform display
   * sway+wayfire: use hyper f1/f2 for brightness, use percentages, use 10% steps
   * refactor reform-hw-setup a bit and set big console font on pocket reform

1.37 (2024-03-20)
=================

   * install /usr/share/reform-setup-wizard/cleanup.d/reform-setup-cleanup.sh
   * install /usr/share/reform-setup-wizard/reform-setup-sway-config

1.36 (2024-03-19)
=================

   * reform-tray: update icon to view-more-symbolic (3 dots)
   * waybar: add mnt logo, add tooltip and instructions for launcher, fix
     battery icons
   * reform-tray: change icon, reorder menu to be more logical, open handbook
     on 'Help'
   * sbin/reform-hw-setup: do not run with set -e

1.35 (2024-03-19)
=================

   * Add support for four new setups:
      - MNT Pocket Reform with i.MX8MP Module
      - MNT Pocket Reform with BPI-CM4 Module
      - MNT Reform 2 with i.MX8MP Module
      - MNT Reform 2 with RCORE RK3588 Module
   * bin/reform-check: check if reform2_lpc is loaded
   * bin/reform-check: check whether dtb and symlinks to it are set up correctly
   * bin/reform-check: instruct to run 'apt update' first
   * sbin/reform-boot-config: do not fail if /boot is not mounted
   * sbin/reform-boot-config: make --help output dependent on the platform
   * sbin/reform-flash-uboot: forbid flashing u-boot to emmc on A311D and
     LS1028A
   * sbin/reform-migrate: give approximate numbers that have to be copied
   * initramfs-tools/hooks/reform: warn instead of error if platform unknown
   * initramfs-tools/scripts/reform: disable manual modprobing
   * flash-kernel/ubootenv.d/00reform2_ubootenv, u-boot-menu/reform.conf: set
     loglevel=3
   * remove X11 settings for etnaviv -- this removes /etc/X11/xorg.conf as well
     as /usr/share/X11/xorg.conf.d/10-reform-etnaviv.conf

1.34 (2024-01-02)
=================

   * etc/skel/.config/sway/config: replace dmps on/off with brightnessctl
     --save and brightnessctl --restore
   * reform-hw-setup: add comment explaining a311d amixer settings
   * reform-boot-config: fix /boot message for a311d
   * reform-boot-config: allow unmount /boot after prompt if current system is
     rescue sd-card
   * reform-boot-config: remove the rescue system disk label if necessary
   * reform-flash-uboot: inform about the DIP switch on imx8mq
   * reform-check: support for reform.debian.net
   * reform-flash-rescue: support for flashing reform.d.n images to emmc
   * stop installing /usr/lib/systemd/system-shutdown/reform-poweroff now that
     the reform-lpc module does the right thing
   * use symlinks to install systemd services to let dh_installsystemd choose
     whether to install into /lib or into /usr/lib
   * etc/reform-help: instruct to run reform-config with sudo
   * lpc/reform2_lpc.c: send poweroff
   * skel: fix qt5 icon theme and dialogs for KDE
   * skel: prevent autostarting of waybar, blueman, pasystray, lxpolkit in
     non-wlroots DEs
   * skel: don't set QT_QPA_PLATFORMTHEME as it interferes with KDE
   * skel: set adwaita cursor theme for gtk apps in sway and wayfire

1.33 (2023-10-16)
=================

   * bin/reform-check: support skipping the first X bytes of flash.bin when
     comparing
   * add multiplatform support in sysimage-v4
   * move remaining scripts from bash to posix shell
   * sbin/reform-setup-encrypted-nvme: compute swap space depending on total
     memory
   * update to latest u-boot 2023-10-10 on all platforms
   * set cma=512M on imx and cma=512M@3G on ls1028a

1.32 (2023-10-10)
=================

   * do not restart reform-sleep.service on upgrades
   * sbin/reform-standby: make 'Device or resource busy' and 'No such device'
     non-fatal
   * run wrap-and-sort -astb
   * update to u-boot 2023-10-10
   * sbin/reform-flash-uboot: skip checks on disks without a partition table
   * install /usr/share/u-boot-menu/conf.d/reform.conf respecting ${bootargs}

1.31 (2023-10-04)
=================

   * bin/reform-check:
      - warn about /etc/flash-kernel/preboot.d/00reform2_preboot and
        /etc/flash-kernel/ubootenv.d/00reform2_ubootenv
      - allow /etc/flash-kernel/machine to not exist on platforms other than
        imx8mq
      - update default content of /etc/default/flash-kernel
      - update list of packages from sysimage-v4
      - make checking for latest u-boot platform dependant
      - warn about missing non-free-firmware on a311d
   * flash-kernel/ubootenv.d/00reform2_ubootenv:
      - respect ${bootargs} again
      - put console=tty1 at the end of the cmdline to make sure that luks
        passphrase prompt shows up there and not on the serial line
   * stop installing /usr/share/u-boot-menu/conf.d/reform.conf as it does not
     allow for platform specific settings -- use /etc/default/u-boot instead

1.30 (2023-09-28)
=================

   * reform-hw-setup: a311d: reload ethernet modules to complete phy reset
   * Update 00reform2_ubootenv
   * reform-tray: add missing dependencies, change reboot/poweroff to systemctl
   * flash-kernel/uboot: add missing reform board variant

1.29 (2023-09-24)
=================

   * flash-kernel/ubootenv.d/00reform2_ubootenv: set bootargs for each platform

1.28 (2023-09-23)
=================

   * initramfs-tools/hooks/reform: also support 'MNT Reform 2 HDMI'
   * flash-kernel: first stab at setting cpu specific kernel command lines in
     ubootenv
   * initramfs-tools: add missing modules for ls1028a display
   * reform-hw-setup: add LS1028A usb workaround and default scaling_governor

1.27 (2023-09-21)
=================

   * copy /boot/ls1028a-mhdpfw.bin into initramfs
   * sbin/reform-flash-rescue: check all partitions of /dev/mmcblk0
   * let reform-tools activate update-initramfs and flash-kernel triggers
   * sbin/reform-migrate: check whether partition for /boot is mounted before
     proceeding

1.26 (2023-09-11)
=================

   * sbin/reform-flash-rescue: change disk labels after dd

1.25 (2023-07-12)
=================

   * updates for sysimage-v4
      - switch default sway terminal to foot and include a nice foot config
      - sway: modernize config, switch to wofi
      - update reform-help
      - update waybar config
      - add wallpaper
      - add default wayfire.ini
      - update reform-flash-rescue's image download URL
      - update reform-desktop-help content
      - skel: add configs for gtk3, qt5ct, dunst
   * let imx8mq specific tools exit early on the wrong platform
   * add a311d support to reform-hw-setup
   * install /usr/share/initramfs-tools/modules.d/reform.conf replacing
     /etc/initramfs-tools/modules
   * new script: reform-synaptic
   * add dependency on parted needed by reform-flash-uboot
   * add Protected: yes to make it really hard to remove
   * add --help option to reform-flash-uboot

1.24 (2023-07-11)
=================

   * sbin/reform-flash-uboot: adjust checksum for u-boot 2023-07-04

1.23 (2023-06-13)
=================

   * reform2-lpc-dkms: add missing header for linux 6.4

1.22 (2023-07-04)
=================

   * bump uboot version to 2023-07-04

1.21 (2023-05-30)
=================

   * reform-check: check for old /etc/flash-kernel/preboot.d/00reform2_preboot
     overwriting /usr/share/flash-kernel/preboot.d/00reform2_preboot

1.20 (2023-04-08)
=================

   * add reform-flash-uboot

1.19 (2023-02-18)
=================

   * reform2-lpc-dkms.dkms: AUTOINSTALL="yes"

1.18 (2023-01-27)
=================

   * install /usr/share/u-boot-menu/conf.d/reform.conf

1.17 (2023-01-27)
=================

   * bump uboot version to 2023-01-25

1.16 (2022-12-18)
=================

   * add reform-check utility
   * etc/profile.d/reform.sh: remove call to unicode_start as its functionality
     is provided automatically by console-setup
   * etc/motd-rescue: adjust message to not specifically talk about eMMC, SDcard
     or NVMe anymore
   * etc/motd: use reform-tools date in message
   * etc/profile.d/reform.sh: export MOZ_ENABLE_WAYLAND and
     _JAVA_AWT_WM_NONREPARENTING
   * sbin/reform-flash-rescue: check all mmcblk0 partitions in a loop before
     proceeding
   * sbin/reform-migrate: expand usage message
   * sbin/reform-setup-encrypted-nvme: mount to tmpdir instead of /mnt
   * sbin/reform-migrate: mount to tmpdir instead of /mnt

1.15 (2022-12-03)
=================

   * rework reform-boot-config
      - support all combinations of:
         * new root partition is already monted as /
         * new root partition lives elsewhere
         * new /boot partition is the same as the already configured one
         * new /boot is already mounted
         * new /boot device doesn't exist
      - error out if anything is still mounted that shouldn't be mounted
      - only mount when necessary
      - only use chroot if new root device is not /
      - use traps to always unmount everything and clean tmpfiles upon
        failure
      - consult /etc/fstab of new root for location of old /boot
      - copy over contents of old /boot to new one if necessary

1.14 (2022-11-06)
=================

   * Disable the raid456 kernel module to prevent losing wm8960audio

1.13 (2022-11-06)
=================

   * install flash-kernel boot scripts to /usr/share instead of /etc
   * flash-kernel/preboot.d/00reform2_preboot: even if ${fdtfile} is set, use
     dtb-${fk_kvers} if it exists

1.12 (2022-10-12)
=================

   * install /usr/share/initramfs-tools/scripts/init-top/reform as a temporary
     workaround to mxsfb producing a blank screen on roughly 50% of boots

1.11 (2022-09-13)
=================

   * reform-{boot-config,setup-encrypted-nvme}: add more cleanup code to exit
     traps and be verbose about script failure
   * reform-boot-config: allow messing up the currently running system by using
     an interactive prompt

1.10 (2022-09-12)
=================

   * add reform2-lpc-dkms package with the reform2_lpc module


1.9 (2022-09-07)
================

   * install /usr/share/X11/xorg.conf.d/10-reform-etnaviv.conf

1.8 (2022-07-09)
================

   * etc/skel/.config/mpv/mpv.conf: set maximum resolution of ytdl to 1080p
   * sway: fix KDE cursor appearing in sway
   * sbin/reform-{flash-rescue,boot-config,migrate,display-config,
     setup-encrypted-nvme}: check if devices are in use before proceeding
   * sbin/reform-boot-config: allow passing the device name explicitly
   * sbin/reform-migrate: add --emmc option
   * sbin/reform-{boot-config,display-config,migrate}: inform about the DIP
     switch if --emmc option is used
   * sbin/reform-setup-encrypted-nvme: replicate what reform-migrate does to
     avoid modifying the currently running system and ask whether /boot should
     be on emmc or sd-card
   * sbin/reform-{boot,display}-config: output meaningful error if
     /dev/mmcblk0p1 is missing
   * sbin/reform-{boot,display}-config: inform about the DIP switch always
   * sbin/reform-{display-config,migrate,setup-encrypted-nvme}: umount in a
     shell trap

1.7 (2022-06-17)
================

   * sbin/reform-flash-rescue: download from main branch instead of old sysimage-v3

1.6 (2022-06-08)
================

   * add etc/skel/.local/bin/kde for KDE Plasma desktop with wayland

1.5 (2022-04-22)
================

   * sbin/reform-boot-config: add option to boot with rootfs on eMMC and
     document ROOTPART envvar
   * sbin/reform-flash-rescue: extend from one-liner to interactive flasher and
     downloader to eMMC

1.4 (2022-03-30)
================

   * sbin/reform-migrate: reuse reform-boot-config to reduce code duplication
   * sbin/reform-setup-encrypted-nvme: use same crypttab options as
     debian-installer
   * sbin/reform-setup-encrypted-nvme: offer to run write resume, crypttab and
     fstab and run reform-migrate
   * sbin/reform-boot-config,reform-migrate: do not overwrite swap settings
   * sbin/reform-display-config: use findmnt instead of grepping mount output
   * sbin/reform-boot-config: allow operating on rootfs other than the currently
     running one
   * sbin/reform-migrate: use here-document to prevent globbing and word
     splitting of $TARGET
   * sbin/reform-migrate: prefixing with x is no longer necessary since bash 2.0
     released in 1996
   * sbin/reform-migrate: abort early if something is mounted on /mnt already
   * sbin/reform-migrate: add instructions how to partition NVMe

1.3 (2022-03-30)
================

   * waybar/config: pass arguments to reform-compstat
   * remove reform-connman-gtk

1.2 (2022-02-20)
================

   * rename etc/motd -> etc/motd-full to avoid conflict with existing /etc/motd
   * reform-hw-setup: some bits got lost when moving from reform-system-image to
     reform-tools
   * choose our pulse profile set when udev finds wm8960audio
   * enable systemd services after installation
   * fixup scripts to work with sysimage-v3

1.1 (2022-02-20)
================

   * Initial release for sysimage-v3
