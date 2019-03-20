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

# Questions

What is the difference?

```sh
user@workstation:~/starlingx/live-build$ ls /usr/share/livecd-rootfs/live-build/auto/
build  clean  config
user@workstation:~/starlingx/live-build$ ls /usr/share/doc/live-build/examples/auto/
build  clean  config
```