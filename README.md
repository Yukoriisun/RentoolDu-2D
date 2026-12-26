# RentoolDu

Single-file Gentoo СUI installer written in **Befunge-98** that generates `make.conf`, `fstab`, and `rentooldu_stage2.sh`, then drops into `chroot`.

## Features
- Disk selection, partitioning via `cfdisk`, formatting (`ext4`, `xfs`, `btrfs`, `f2fs`, `jfs`, `reiserfs`), and mounting to `/mnt/gentoo`
- Init/profile selection and downloading the latest `stage3` from `distfiles.gentoo.org` (or a manual URL)
- Timezone selection from `/usr/share/zoneinfo`, hostname, and user setup
- `/etc/portage/make.conf` generation (`CFLAGS`, `MAKEOPTS`, `VIDEO_CARDS`, `INPUT_DEVICES`, `L10N`, `ACCEPT_LICENSE`) and a checklist of **all** USE flags from `use.desc` + `use.local.desc`
- DE/WM and Display Manager selection
- Kernel build (`gentoo-sources` + `make menuconfig`, `gentoo-kernel-bin`, `gentoo-kernel`) and bootloader (`grub`, `systemd-boot`, `efibootmgr`, `syslinux`)
- Auto-generation of `/etc/fstab` and `/root/rentooldu_stage2.sh`, running in `chroot`
- Operation log saved to `/tmp/rentooldu.log`

## Dependencies
To build:
- `rjakfis`
Download Rjakfis: "https://github.com/DrEpstein/Rjakfis/"

At runtime:
- `curl`, `tar`, `lsblk`, `blkid`, `cfdisk`, `mount`, `umount`, `chroot`, `less`
- `mkfs.*` for the selected filesystem

## Build and Run
```sh
./rjakfis build /tmp/RTD.b98 -o rtd && ./rtd
```
or use cfunge

