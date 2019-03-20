# Working

```sh
user@workstation:~/starlingx$ sudo apt-get install live-build livecd-rootfs partimage qemu-user-static systemd-container xorriso
```

```sh
user@workstation:~/starlingx$ lb -v
3.0~a57-1
```

## Debian

```sh
$ lb config noauto \
  --architectures amd64 \
  --binary-images iso-hybrid \
  --archive-areas "main contrib non-free" \
  --bootappend-live "boot=live persistence components hostname=starlingx username=user sudo"\
  "${@}"
```

```sh
/home/user/starlingx/docker-automated-minig-os-builder
```

## Ubuntu

- [Ubuntu 16.04: Create customized LiveDVD](https://www.hiroom2.com/2016/06/10/ubuntu-16-04-create-customized-livedvd/)

```sh
lb config noauto \
   --mode ubuntu \
   --architecture i386\
   --binary-images iso-hybrid \
   --binary-filesystem fat16 \
   --bootstrap debootstrap \
   --parent-mirror-bootstrap http://us.archive.ubuntu.com/ubuntu/ \
   --parent-mirror-binary http://us.archive.ubuntu.com/ubuntu/ \
   --parent-mirror-binary-security http://us.archive.ubuntu.com/ubuntu/ \
   --mirror-bootstrap http://us.archive.ubuntu.com/ubuntu/ \
   --archive-areas "main universe multiverse" \
   --parent-archive-areas "main universe multiverse" \
   --parent-distribution precise --distribution precise \
   --mirror-binary http://us.archive.ubuntu.com/ubuntu/ \
   --apt-options "--yes --force-yes --option APT::Install-Recommends=true" \
   --initramfs-compression gzip \
   --linux-flavours "generic"
```

# Not Working

## Ubuntu

```sh
$ lb config noauto \
  --clean \
  --ignore-system-defaults \
  --mode ubuntu \
  --archive-areas "main universe restricted multiverse" \
  --apt-recommends false \
  --bootappend-live "boot=casper splash quiet --" \
  --parent-mirror-bootstrap http://archive.ubuntu.com/ubuntu \
  --parent-mirror-chroot http://archive.ubuntu.com/ubuntu \
  --parent-mirror-chroot-security http://security.ubuntu.com/ubuntu \
  --parent-mirror-binary http://archive.ubuntu.com/ubuntu \
  --parent-mirror-binary-security http://security.ubuntu.com/ubuntu \
  --mirror-bootstrap http://archive.ubuntu.com/ubuntu \
  --mirror-chroot http://archive.ubuntu.com/ubuntu \
  --mirror-chroot-security http://security.ubuntu.com/ubuntu \
  --mirror-binary http://archive.ubuntu.com/ubuntu \
  --mirror-binary-security http://security.ubuntu.com/ubuntu \
  --firmware-chroot false \
  --firmware-binary false \
  --linux-flavours "" \
  --linux-packages linux-kernel-generic \
  --debian-installer live \
  --apt-indices false \
  --backports true \
  --updates true \
  --initramfs auto \
  --zsync false \
  --binary-images iso-hybrid  \
  --architecture amd64 \
  --keyring-packages ubuntu-keyring
```

```sh
lb config noauto \
   --mode ubuntu \
   --distribution xenial \
   --keyring-packages ubuntu-keyring \
   --memtest "none" \
   --source false \
   --build-with-chroot false \
   --parent-mirror-bootstrap http://archive.ubuntu.com/ubuntu \
   --parent-archive-areas http://archive.ubuntu.com/ubuntu \
   --apt-source-archives false \
   --linux-flavours "generic" \
   --initsystem none \
   --bootloader "none" \
   --initramfs-compression lzma \
   --bootappend-live "hostname=starlingx username=user"
```

# Clean

```sh
lb config noauto --mode ubuntu --linux-flavours generic-hwe-16.04 --parent-archive-areas "main universe" --parent-mirror-chroot http://archive.ubuntu.com/ubuntu --binary-images iso-hybrid
sed -i 's/stretch/xenial/g' config/bootstrap
sudo lb build
```

```sh
lb config no auto --clean --ignore-system-defaults --mode ubuntu --archive-areas "main universe restricted multiverse" --linux-packages linux-image --apt-recommends false --bootappend-live "boot=casper splash quiet --" --parent-mirror-bootstrap http://archive.ubuntu.com/ubuntu --parent-mirror-chroot http://archive.ubuntu.com/ubuntu --parent-mirror-chroot-security http://security.ubuntu.com/ubuntu --parent-mirror-binary http://archive.ubuntu.com/ubuntu --parent-mirror-binary-security http://security.ubuntu.com/ubuntu --mirror-bootstrap http://archive.ubuntu.com/ubuntu --mirror-chroot http://archive.ubuntu.com/ubuntu --mirror-chroot-security http://security.ubuntu.com/ubuntu --mirror-binary http://archive.ubuntu.com/ubuntu --mirror-binary-security http://security.ubuntu.com/ubuntu --firmware-chroot false --firmware-binary false --linux-flavours generic --debian-installer false --apt-indices false --backports true --updates true --initramfs casper --zsync false --binary-images iso-hybrid
sed -i 's/stretch/xenial/g' config/bootstrap
sudo lb build
```

```sh
lb config no auto \
--clean \
--ignore-system-defaults \
--mode ubuntu \
--archive-areas "main universe restricted multiverse" \
--linux-packages linux-image \
--apt-recommends false \
--bootappend-live "boot=casper splash quiet --" \
--parent-mirror-bootstrap http://archive.ubuntu.com/ubuntu \
--parent-mirror-chroot http://archive.ubuntu.com/ubuntu \
--parent-mirror-chroot-security http://security.ubuntu.com/ubuntu \
--parent-mirror-binary http://archive.ubuntu.com/ubuntu \
--parent-mirror-binary-security http://security.ubuntu.com/ubuntu \
--mirror-bootstrap http://archive.ubuntu.com/ubuntu \
--mirror-chroot http://archive.ubuntu.com/ubuntu \
--mirror-chroot-security http://security.ubuntu.com/ubuntu \
--mirror-binary http://archive.ubuntu.com/ubuntu \
--mirror-binary-security http://security.ubuntu.com/ubuntu \
--firmware-chroot false \
--firmware-binary false \
--linux-flavours generic \
--debian-installer false \
--apt-indices false \
--backports true \
--updates true \
--initramfs casper \
--zsync false
sed -i 's/stretch/xenial/g' config/bootstrap
sudo lb build
```

```sh
$ lb clean
$ lb clean --cache
$ lb clean --all
```

```sh
$ lb clean --purge
```

```sh
user@workstation:~/starlingx/lb/lb/t$ lb config no auto --clean --ignore-system-defaults --mode ubuntu --archive-areas "main universe restricted multiverse" --linux-packages linux-image-generic --apt-recommends false --bootappend-live "boot=casper splash quiet --" --parent-mirror-bootstrap http://archive.ubuntu.com/ubuntu --parent-mirror-chroot http://archive.ubuntu.com/ubuntu --parent-mirror-chroot-security http://security.ubuntu.com/ubuntu --parent-mirror-binary http://archive.ubuntu.com/ubuntu --parent-mirror-binary-security http://security.ubuntu.com/ubuntu --mirror-bootstrap http://archive.ubuntu.com/ubuntu --mirror-chroot http://archive.ubuntu.com/ubuntu --mirror-chroot-security http://security.ubuntu.com/ubuntu --mirror-binary http://archive.ubuntu.com/ubuntu --mirror-binary-security http://security.ubuntu.com/ubuntu --firmware-chroot false --firmware-binary false --linux-flavours generic --debian-installer live --apt-indices false --backports true --updates true --initramfs auto --zsync false --binary-images iso-hybrid  --architecture amd64 --linux-flavours amd64 --keyring-packages ubuntu-keyring
[2019-03-19 23:46:17] lb config no auto --clean --ignore-system-defaults --mode ubuntu --archive-areas main universe restricted multiverse --linux-packages linux-image-generic --apt-recommends false --bootappend-live boot=casper splash quiet -- --parent-mirror-bootstrap http://archive.ubuntu.com/ubuntu --parent-mirror-chroot http://archive.ubuntu.com/ubuntu --parent-mirror-chroot-security http://security.ubuntu.com/ubuntu --parent-mirror-binary http://archive.ubuntu.com/ubuntu --parent-mirror-binary-security http://security.ubuntu.com/ubuntu --mirror-bootstrap http://archive.ubuntu.com/ubuntu --mirror-chroot http://archive.ubuntu.com/ubuntu --mirror-chroot-security http://security.ubuntu.com/ubuntu --mirror-binary http://archive.ubuntu.com/ubuntu --mirror-binary-security http://security.ubuntu.com/ubuntu --firmware-chroot false --firmware-binary false --linux-flavours generic --debian-installer live --apt-indices false --backports true --updates true --initramfs auto --zsync false --binary-images iso-hybrid --architecture amd64 --linux-flavours amd64 --keyring-packages ubuntu-keyring
P: Creating config tree for a ubuntu/stretch/amd64 system
P: Symlinking hooks...
```

```sh
user@workstation:~/starlingx/lb/lb/t$ grep -r stretch
config/build:Distribution: stretch
config/binary:LB_DEBIAN_INSTALLER_DISTRIBUTION="stretch"
config/bootstrap:# (Default: stretch)
config/bootstrap:LB_DISTRIBUTION="stretch"
config/bootstrap:# (Default: stretch)
config/bootstrap:LB_PARENT_DISTRIBUTION="stretch"
config/bootstrap:# (Default: stretch)
config/bootstrap:LB_PARENT_DEBIAN_INSTALLER_DISTRIBUTION="stretch"
```

```sh
user@workstation:~/starlingx/lb/lb/t$ sed -i 's/stretch/xenial/g' config/bootstrap
user@workstation:~/starlingx/lb/lb/t$ sed -i 's/stretch/xenial/g' config/build
user@workstation:~/starlingx/lb/lb/t$ sed -i 's/stretch/xenial/g' config/binary
```

# Questions

What is the difference?

```sh
user@workstation:~/starlingx/live-build$ ls /usr/share/livecd-rootfs/live-build/auto/
build  clean  config
user@workstation:~/starlingx/live-build$ ls /usr/share/doc/live-build/examples/auto/
build  clean  config
```