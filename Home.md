Welcome to the live-build wiki!

# New Repository

```sh
user@workstation:~/starlingx$ mkdir live-build
```


```sh
user@workstation:~/starlingx$ cd live-build/
user@workstation:~/starlingx/live-build$ 
```

```sh
user@workstation:~/starlingx/live-build$ lb config
[2019-03-13 20:53:56] lb_config 
P: Considering defaults defined in /etc/live/build.conf
P: Creating config tree for a ubuntu/amd64 system
```

```sh
user@workstation:~/starlingx/live-build$ tree -L 5 .
.
├── auto
├── config
│   ├── apt
│   ├── archives
│   ├── binary
│   ├── bootstrap
│   ├── build
│   ├── chroot
│   ├── common
│   ├── debian-installer
│   ├── hooks
│   │   ├── live
│   │   │   ├── 0010-disable-kexec-tools.hook.chroot -> /usr/share/live/build/hooks/live/0010-disable-kexec-tools.hook.chroot
│   │   │   └── 0050-disable-sysvinit-tmpfs.hook.chroot -> /usr/share/live/build/hooks/live/0050-disable-sysvinit-tmpfs.hook.chroot
│   │   └── normal
│   │       ├── 0020-create-mtab-symlink.hook.chroot -> /usr/share/live/build/hooks/normal/0020-create-mtab-symlink.hook.chroot
│   │       ├── 0030-enable-cryptsetup.hook.chroot -> /usr/share/live/build/hooks/normal/0030-enable-cryptsetup.hook.chroot
│   │       ├── 0040-create-locales-files.hook.chroot -> /usr/share/live/build/hooks/normal/0040-create-locales-files.hook.chroot
│   │       ├── 0100-remove-adjtime-configuration.hook.chroot -> /usr/share/live/build/hooks/normal/0100-remove-adjtime-configuration.hook.chroot
│   │       ├── 0110-remove-backup-files.hook.chroot -> /usr/share/live/build/hooks/normal/0110-remove-backup-files.hook.chroot
│   │       ├── 0120-remove-dbus-machine-id.hook.chroot -> /usr/share/live/build/hooks/normal/0120-remove-dbus-machine-id.hook.chroot
│   │       ├── 0130-remove-gnome-icon-cache.hook.chroot -> /usr/share/live/build/hooks/normal/0130-remove-gnome-icon-cache.hook.chroot
│   │       ├── 0140-remove-log-files.hook.chroot -> /usr/share/live/build/hooks/normal/0140-remove-log-files.hook.chroot
│   │       ├── 0150-remove-mdadm-configuration.hook.chroot -> /usr/share/live/build/hooks/normal/0150-remove-mdadm-configuration.hook.chroot
│   │       ├── 0160-remove-openssh-server-host-keys.hook.chroot -> /usr/share/live/build/hooks/normal/0160-remove-openssh-server-host-keys.hook.chroot
│   │       ├── 0170-remove-python-py.hook.chroot -> /usr/share/live/build/hooks/normal/0170-remove-python-py.hook.chroot
│   │       ├── 0180-remove-systemd-machine-id.hook.chroot -> /usr/share/live/build/hooks/normal/0180-remove-systemd-machine-id.hook.chroot
│   │       ├── 0190-remove-temporary-files.hook.chroot -> /usr/share/live/build/hooks/normal/0190-remove-temporary-files.hook.chroot
│   │       ├── 0195-remove-ssl-cert-snakeoil.hook.chroot -> /usr/share/live/build/hooks/normal/0195-remove-ssl-cert-snakeoil.hook.chroot
│   │       ├── 0200-remove-udev-persistent-cd-rules.hook.chroot -> /usr/share/live/build/hooks/normal/0200-remove-udev-persistent-cd-rules.hook.chroot
│   │       ├── 0300-remove-udev-persistent-net-rules.hook.chroot -> /usr/share/live/build/hooks/normal/0300-remove-udev-persistent-net-rules.hook.chroot
│   │       ├── 0400-update-apt-file-cache.hook.chroot -> /usr/share/live/build/hooks/normal/0400-update-apt-file-cache.hook.chroot
│   │       ├── 0410-update-apt-xapian-index.hook.chroot -> /usr/share/live/build/hooks/normal/0410-update-apt-xapian-index.hook.chroot
│   │       ├── 0420-update-glx-alternative.hook.chroot -> /usr/share/live/build/hooks/normal/0420-update-glx-alternative.hook.chroot
│   │       ├── 0430-update-mlocate-database.hook.chroot -> /usr/share/live/build/hooks/normal/0430-update-mlocate-database.hook.chroot
│   │       └── 0440-update-nvidia-alternative.hook.chroot -> /usr/share/live/build/hooks/normal/0440-update-nvidia-alternative.hook.chroot
│   ├── includes
│   ├── includes.binary
│   ├── includes.bootstrap
│   ├── includes.chroot
│   ├── includes.installer
│   ├── includes.source
│   ├── package-lists
│   │   └── live.list.chroot
│   ├── packages
│   ├── packages.binary
│   ├── packages.chroot
│   ├── preseed
│   ├── rootfs
│   └── source
└── local
    └── bin

22 directories, 30 files
```

```sh
user@workstation:~/starlingx/live-build$ sudo lb clean --all; sudo lb clean --cache
```

```sh
user@workstation:~/starlingx/live-build$ sudo lb build
```

```sh
user@workstation:~/starlingx/live-build$ qemu-img create disk.img +30G
Formatting 'disk.img', fmt=raw size=32212254720
```

```sh
user@workstation:~/live-build$ qemu-system-x86_64 -enable-kvm -machine accel=kvm -hda disk.img -boot d -cdrom live-image-amd64.hybrid.iso -m 4096
```

```sh
user@workstation:~/starlingx/live-build$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	.build/binary_checksums
	.build/binary_chroot
	.build/binary_disk
	.build/binary_iso
	.build/binary_linux-image
	.build/binary_manifest
	.build/binary_memtest
	.build/binary_rootfs
	.build/binary_syslinux
	.build/bootstrap
	.build/bootstrap_cache.save
	.build/chroot_apt
	.build/chroot_archives
	.build/chroot_debianchroot
	.build/chroot_dpkg
	.build/chroot_hacks
	.build/chroot_hostname
	.build/chroot_hosts
	.build/chroot_install-packages.install
	.build/chroot_install-packages.live
	.build/chroot_linux-image
	.build/chroot_live-packages
	.build/chroot_resolv
	.build/chroot_sysv-rc
	.build/chroot_upstart
	binary.contents
	binary.hybrid.iso
	binary.packages
	binary/
	build.log
	cache/
	chroot.headers
	chroot.packages.install
	chroot.packages.live
	chroot/
```

# Live-build Repository

```sh
user@workstation:~/starlingx$ git clone https://github.com/tajtli/live-build.git                                                                                                              
Cloning into 'live-build'...
```

```sh
 2366  mv gitignore .gitignore
 2367  git add .gitignore 
 2368  git status
 2369  git commit -s
 2370  git status
 2371  git diff
 2372  clear
 2373  ls
 2374  git status
 2375  git log
 2376  git reset --hard
 2377  clear
 2378  git status
 2379  ls auto/auto/
 2380  clear
 2381  ls
 2382  vim auto/config 
 2383  lb config --distribution wheezy --architectures amd64 --binary-images netboot --debconf-frontend dialog --chroot-filesystem squashfs --parent-mirror-bootstrap http://mirrors.kernel.org/debian/ --parent-mirror-chroot-security http://mirrors.kernel.org/debian-security/ --parent-mirror-binary http://mirrors.kernel.org/debian/ --parent-mirror-binary-security http://mirrors.kernel.org/debian-security/ --mirror-bootstrap http://mirrors.kernel.org/debian/ --mirror-chroot-security http://mirrors.kernel.org/debian-security/ --mirror-binary http://mirrors.kernel.org/debian/ --mirror-binary-security http://mirrors.kernel.org/debian-security/ --archive-areas "main non-free contrib" --apt-options "--force-yes --yes" --bootappend-live "keyboard-layouts=en"
 2384  vim auto/config 
 2385  clear
 2386  ls
 2387  lb build
 2388  sudo lb build
 2389  ls
 2390  lb config
 2391  lb build
 2392  sudo lb build
 2393  sudo lb clean --all
 2394  lb config
 2395  sudo lb build
 2396  ls
 2397  history
```

```sh
 2403  lb config
 2404  sudo lb build
 2405  ls
 2406  sudo lb clean --all
 2407  lb config --distribution wheezy --architectures amd64 --binary-images iso-hybrid --debconf-frontend dialog --chroot-filesystem squashfs --parent-mirror-bootstrap http://mirrors.kernel.org/debian/ --parent-mirror-chroot-security http://mirrors.kernel.org/debian-security/ --parent-mirror-binary http://mirrors.kernel.org/debian/ --parent-mirror-binary-security http://mirrors.kernel.org/debian-security/ --mirror-bootstrap http://mirrors.kernel.org/debian/ --mirror-chroot-security http://mirrors.kernel.org/debian-security/ --mirror-binary http://mirrors.kernel.org/debian/ --mirror-binary-security http://mirrors.kernel.org/debian-security/ --archive-areas "main non-free contrib" --apt-options "--force-yes --yes" --bootappend-live "keyboard-layouts=en"
 2408  lb config
 2409  sudo lb clean --all
 2410  sudo lb build
 2411  ls
 2412  history
```

```sh
user@workstation:~/starlingx/live-build$ lb config --mode ubuntu --distribution xenial --architectures amd64 --binary-images iso-hybrid --apt-options "--force-yes --yes" --bootappend-live "keyboard-layouts=en"
```

```sh
user@workstation:~/starlingx/live-build/live-build$ lb config noauto --mode ubuntu --linux-flavours generic-hwe-16.04 --parent-archive-areas "main universe" --parent-mirror-chroot http://arc
hive.ubuntu.com/ubuntu                                                                                                                                                                        
user@workstation:~/starlingx/live-build/live-build$ sed -i 's/precise/xenial/g' config/bootstrap                                                                                              
user@workstation:~/starlingx/live-build/live-build$ sudo lb build                                                                                                                             
```