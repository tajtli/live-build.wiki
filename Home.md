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
│   ├── archives
│   ├── binary
│   ├── binary_debian-installer
│   ├── binary_grub
│   ├── binary_rootfs
│   ├── binary_syslinux
│   ├── bootstrap
│   ├── chroot
│   ├── chroot_apt
│   ├── common
│   ├── hooks
│   ├── includes
│   ├── includes.binary
│   ├── includes.binary_debian-installer
│   ├── includes.chroot
│   ├── package-lists
│   ├── packages
│   ├── packages.binary
│   ├── packages.chroot
│   ├── preseed
│   ├── source
│   └── templates
├── local
│   ├── functions
│   └── scripts
└── README.md
```

```sh
user@workstation:~/starlingx/live-build$ sudo lb clean
[2019-03-13 21:02:49] lb_clean 
P: Cleaning chroot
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