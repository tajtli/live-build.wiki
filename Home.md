Welcome to the live-build wiki!

```sh
user@workstation:~/live-build$ lb config
[2019-03-13 20:53:56] lb_config 
P: Considering defaults defined in /etc/live/build.conf
P: Creating config tree for a ubuntu/amd64 system
```

```sh
user@workstation:~/live-build$ tree -L 5 .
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
user@workstation:~/live-build$ sudo lb clean
[2019-03-13 21:02:49] lb_clean 
P: Cleaning chroot
```

```sh
user@workstation:~/live-build$ sudo lb build
```