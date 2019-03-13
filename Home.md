# StarlingX Linux Kernel LTS Wiki Home

- [Linux Kernel Releases Ubuntu Versions GA](#linux-kernel-releases-ubuntu-bionic-ga)
- [Linux Kernel Releases Ubuntu Versions HWE](#linux-kernel-releases-ubuntu-bionic-hwe)
- [Linux Kernel Ubuntu Bionic HWE Build Git](#linux-kernel-ubuntu-bionic-hwe-build-git)
- [Linux Kernel Ubuntu Bionic GA Build Source](#linux-kernel-ubuntu-bionic-ga-build-source)

## Linux Kernel Releases Ubuntu Bionic GA

```sh
user@workstation:~/ubuntu-bionic$ git log --tags --simplify-by-decoration --pretty=format:'%ai %h %d' | grep "Ubuntu-4.15"
2019-02-06 04:57:22 +0000 aa07f7d  (tag: Ubuntu-4.15.0-46.49)
2019-01-29 16:39:15 +0100 ffdd392  (tag: Ubuntu-4.15.0-45.48, origin/master, origin/HEAD, local-hwe)
2019-01-14 09:38:05 +0000 f162c0d  (tag: Ubuntu-4.15.0-44.47)
2018-12-06 13:52:12 +0000 9f3c416  (tag: Ubuntu-4.15.0-43.46)
2018-11-15 17:01:47 -0200 3f1c3bb  (tag: Ubuntu-4.15.0-42.45)
2018-11-15 13:05:44 -0200 4958b3a  (tag: Ubuntu-4.15.0-41.44)
2018-11-09 17:29:18 -0200 53e065b  (tag: Ubuntu-4.15.0-40.43)
2018-10-23 14:44:55 +0000 cd8f1d8  (tag: Ubuntu-4.15.0-39.42)
2018-10-10 11:20:36 +0200 513f0eb  (tag: Ubuntu-4.15.0-38.41)
2018-10-02 14:33:09 +0200 5de3e10  (tag: Ubuntu-4.15.0-37.40)
2018-09-24 16:09:56 +0200 fd01374  (tag: Ubuntu-4.15.0-36.39)
2018-09-12 11:39:30 +0200 d5bad41  (tag: Ubuntu-4.15.0-35.38)
2018-08-27 16:45:36 +0200 ffaad0a  (tag: Ubuntu-4.15.0-34.37)
2018-08-15 14:50:38 +0200 22df153  (tag: Ubuntu-4.15.0-33.36)
2018-08-09 18:09:26 +0200 4fb41d2  (tag: Ubuntu-4.15.0-32.35)
2018-08-09 18:09:26 +0200 4636db1  (tag: Ubuntu-4.15.0-32.34)
2018-08-02 12:53:50 +0200 a89ec63  (tag: Ubuntu-4.15.0-31.33)
2018-07-26 17:26:41 +0200 8eab2f5  (tag: Ubuntu-4.15.0-30.32)
2018-07-17 17:20:31 +0200 2fb7216  (tag: Ubuntu-4.15.0-29.31)
2018-07-12 09:48:40 -0700 a56b5ff  (tag: Ubuntu-4.15.0-28.30)
2018-07-10 23:55:04 +0000 4ba82c2  (tag: Ubuntu-4.15.0-27.29)
2018-07-04 17:56:19 +0200 0f736e8  (tag: Ubuntu-4.15.0-26.28)
2018-07-01 23:14:30 +0000 1de0dc5  (tag: Ubuntu-4.15.0-25.27)
2018-06-12 18:07:07 +0200 084f3ff  (tag: Ubuntu-4.15.0-24.26)
2018-05-23 18:56:27 +0200 b7be50f  (tag: Ubuntu-4.15.0-23.25)
2018-05-14 09:21:12 +0200 9a19547  (tag: Ubuntu-4.15.0-22.24)
2018-04-30 15:03:20 -0300 a628e8a  (tag: Ubuntu-4.15.0-21.22)
2018-04-23 23:41:43 -0500 d4174ba  (tag: Ubuntu-4.15.0-20.21)
2018-04-21 17:17:21 -0500 25d7cdb  (tag: Ubuntu-4.15.0-19.20)
2018-04-19 18:10:47 -0300 d3c5dfb  (tag: Ubuntu-4.15.0-18.19)
2018-04-16 14:17:53 -0500 62b0412  (tag: Ubuntu-4.15.0-17.18)
2018-04-13 15:18:03 -0300 9bdd96d  (tag: Ubuntu-4.15.0-16.17)
2018-04-04 08:26:46 -0500 9b4816d  (tag: Ubuntu-4.15.0-15.16)
2018-04-02 16:09:51 -0300 e4a338d3  (tag: Ubuntu-4.15.0-14.15)
2018-03-16 15:49:01 -0300 6dc5db9  (tag: Ubuntu-4.15.0-13.14)
2018-03-07 16:00:48 +0100 f02c5a4  (tag: Ubuntu-4.15.0-12.13)
2018-02-23 08:31:44 -0600 10c9d95  (tag: Ubuntu-4.15.0-11.12)
2018-02-13 11:34:40 -0600 1221ffa  (tag: Ubuntu-4.15.0-10.11)
2018-02-08 11:25:18 -0600 005c789  (tag: Ubuntu-4.15.0-9.10)
```

```sh
user@workstation:~/ubuntu-bionic$ git log Ubuntu-4.15.0-46.49..Ubuntu-4.15.0-41.44 --stat
```

## Linux Kernel Releases Ubuntu Bionic HWE

> HWE -eq Hardware Enablement
> Based in Linux Kernel v4.18

```sh
user@workstation:~/ubuntu-bionic$ git log --tags --simplify-by-decoration --pretty=format:'%ai %h %d' | grep "hwe"
2019-02-12 12:06:25 +0100 8eb0ea3  (tag: Ubuntu-hwe-4.18.0-16.17_18.04.1, origin/hwe)
2019-02-07 12:10:46 +0100 fd277d0  (tag: Ubuntu-hwe-4.18.0-15.16_18.04.1)
2019-01-29 16:39:15 +0100 ffdd392  (tag: Ubuntu-4.15.0-45.48, origin/master, origin/HEAD, local-hwe)
2019-01-14 10:34:20 +0100 bdfb0a89  (tag: Ubuntu-hwe-4.18.0-14.15_18.04.1)
2018-12-06 10:58:26 +0000 8a34f62  (tag: Ubuntu-hwe-4.18.0-13.14_18.04.1)
2018-11-22 14:44:25 +0100 8dbc562  (tag: Ubuntu-hwe-4.18.0-12.13_18.04.2)
2018-11-19 15:59:01 -0200 4ed0745  (tag: Ubuntu-hwe-4.18.0-12.13_18.04.1, origin/hwe-edge)
2018-10-25 11:58:29 +0200 59d372d  (tag: Ubuntu-hwe-4.18.0-11.12_18.04.1)
2018-10-08 14:11:30 -0300 3de9245  (tag: Ubuntu-hwe-4.18.0-9.10_18.04.1)
2018-09-11 14:47:31 -0300 16f9a35  (tag: Ubuntu-hwe-4.18.0-8.9_18.04.1)
```

```sh
user@workstation:~/ubuntu-bionic$ git log Ubuntu-hwe-4.18.0-16.17_18.04.1..Ubuntu-hwe-4.18.0-15.16_18.04.1 --stat
```

## Linux Kernel Ubuntu Bionic HWE Build Git

> HWE = Hardware Enablement

```sh
user@workstation:~/$ git clone git://kernel.ubuntu.com/ubuntu/ubuntu-bionic.git
user@workstation:~/$ cd ubuntu-bionic
user@workstation:~/ubuntu-bionic$ git checkout -b origin/hwe origin/hwe
Branch origin/hwe set up to track remote branch hwe from origin.
Switched to a new branch 'origin/hwe'
user@workstation:~/ubuntu-bionic$ cp -a /usr/share/kernel-package ubuntu-package
```

```sh
user@workstation:~/ubuntu-bionic$ touch REPORTING-BUGS
```

```sh
user@workstation:~/ubuntu-bionic$ wget https://raw.githubusercontent.com/tajtli/lts/master/starlingx/v4.18/0001-StarlingX-Death-of-Arbitrary-Process-Notification.patch
user@workstation:~/ubuntu-bionic$ wget https://raw.githubusercontent.com/tajtli/lts/master/starlingx/v4.18/0002-StarlingX-Kernel-Threads-Compute-CPU-Affinity.patch
user@workstation:~/ubuntu-bionic$ wget https://raw.githubusercontent.com/tajtli/lts/master/starlingx/v4.18/0003-StarlingX-Kernel-Threads-Workqueues-IRQs.patch
user@workstation:~/ubuntu-bionic$ wget https://raw.githubusercontent.com/tajtli/lts/master/starlingx/v4.18/0004-StarlingX-Kernel-Threads-iSCSI.patch
```

```sh
user@workstation:~/ubuntu-bionic$ git am 0001-StarlingX-Death-of-Arbitrary-Process-Notification.patch
Applying: StarlingX: Death of Arbitrary Process Notification
user@workstation:~/ubuntu-bionic$ git am 0002-StarlingX-Kernel-Threads-Compute-CPU-Affinity.patch
Applying: StarlingX: Kernel Threads Compute CPU Affinity
user@workstation:~/ubuntu-bionic$ git am 0003-StarlingX-Kernel-Threads-Workqueues-IRQs.patch
Applying: StarlingX: Kernel Threads Workqueues IRQs
user@workstation:~/ubuntu-bionic$ git am 0004-StarlingX-Kernel-Threads-iSCSI.patch
Applying: StarlingX: Kernel Threads iSCSI
```

```sh
user@workstation:~/ubuntu-bionic$ CONCURRENCY_LEVEL=`getconf _NPROCESSORS_ONLN` fakeroot make-kpkg --initrd --append-to-version=-custom-hwe --overlay-dir=ubuntu-package kernel_image kernel_headers
```

```sh
user@workstation:~/ubuntu-bionic$ ls -al ../
-rw-r--r--   1 user user  9319330 mar  6 04:21 linux-headers-4.18.20-custom-hwe+_4.18.20-custom-hwe+-10.00.Custom_amd64.deb
-rw-r--r--   1 user user 53440362 mar  6 04:19 linux-image-4.18.20-custom-hwe+_4.18.20-custom-hwe+-10.00.Custom_amd64.deb
```

```sh
user@workstation:~/ubuntu-bionic$ sudo dpkg -i ../linux-headers-4.18.20-custom-hwe+_4.18.20-custom-hwe+-10.00.Custom_amd64.deb 
user@workstation:~/ubuntu-bionic$ sudo dpkg -i ../linux-image-4.18.20-custom-hwe+_4.18.20-custom-hwe+-10.00.Custom_amd64.deb 
```

## Linux Kernel Ubuntu Bionic GA Build Source

## References

- [Ubuntu Package Repository Linux-Source](https://packages.ubuntu.com/search?keywords=linux-source&searchon=names)

### Pbuilder

```sh
user@workstation:~$ sudo apt install ubuntu-dev-tools
user@workstation:~$ sudo apt-get install devscripts pbuilder dh-make fakeroot debian-archive-keyring
```

```sh
user@workstation:~/starlingx/kernel/ubuntu/linux-hwe-4.15.0$ sudo pbuilder create
I: Distribution is xenial.
I: Current time: Wed Mar 13 06:08:26 CST 2019
I: pbuilder-time-stamp: 1552478906
I: Building the build environment
I: running debootstrap
...
I: installing dummy policy-rc.d
Get:1 file:/usr/local/mydebs ./ InRelease
Ign:1 file:/usr/local/mydebs ./ InRelease
Get:2 file:/usr/local/mydebs ./ Release
Ign:2 file:/usr/local/mydebs ./ Release
Get:3 file:/usr/local/mydebs ./ Packages
Ign:3 file:/usr/local/mydebs ./ Packages
Get:3 file:/usr/local/mydebs ./ Packages
Ign:3 file:/usr/local/mydebs ./ Packages
Get:3 file:/usr/local/mydebs ./ Packages
Ign:3 file:/usr/local/mydebs ./ Packages
Get:3 file:/usr/local/mydebs ./ Packages
Ign:3 file:/usr/local/mydebs ./ Packages
Get:3 file:/usr/local/mydebs ./ Packages
Ign:3 file:/usr/local/mydebs ./ Packages
Get:3 file:/usr/local/mydebs ./ Packages
Err:3 file:/usr/local/mydebs ./ Packages
  File not found - /usr/local/mydebs/./Packages (2: No such file or directory)
Get:4 http://mx.archive.ubuntu.com/ubuntu xenial InRelease [247 kB]
Fetched 247 kB in 1s (150 kB/s)
Reading package lists...
E: Failed to fetch file:/usr/local/mydebs/./Packages  File not found - /usr/local/mydebs/./Packages (2: No such file or directory)
E: Some index files failed to download. They have been ignored, or old ones used instead.
I: unmounting /usr/local/mydebs/ filesystem
I: unmounting dev/pts filesystem
I: unmounting run/shm filesystem
I: unmounting proc filesystem
I: cleaning the build env 
I: removing directory /var/cache/pbuilder/build/19596 and its subdirectories
```

```sh
user@workstation:~/starlingx/kernel/ubuntu/linux-hwe-4.15.0$ sudo pbuilder --update
```

```
user@workstation:~/starlingx/kernel/ubuntu$ sudo pbuilder --build linux-hwe_4.15.0-46.49~16.04.1.dsc
I: using fakeroot in build.
I: pbuilder: network access will be disabled during build
I: Current time: Wed Mar 13 06:34:34 CST 2019
I: pbuilder-time-stamp: 1552480474
I: Building the build Environment
I: extracting base tarball [/var/cache/pbuilder/base.tgz]
I: copying local configuration
W: No local /etc/mailname to copy, relying on /var/cache/pbuilder/build/7504/etc/mailname to be correct
I: mounting /proc filesystem
I: mounting /run/shm filesystem
I: mounting /dev/pts filesystem
I: Mounting /usr/local/mydebs/
I: policy-rc.d already exists
W: no hooks of type H found -- ignoring
I: Obtaining the cached apt archive contents
I: Installing the build-deps
I: user script /var/cache/pbuilder/build/7504/tmp/hooks/D70results starting
dpkg-scanpackages: info: Wrote 0 entries to output Packages file.
Get:1 http://mx.archive.ubuntu.com/ubuntu xenial InRelease [247 kB]
Fetched 247 kB in 1s (137 kB/s)    
Reading package lists... Done
I: user script /var/cache/pbuilder/build/7504/tmp/hooks/D70results finished
 -> Attempting to satisfy build-dependencies
 -> Creating pbuilder-satisfydepends-dummy package
Package: pbuilder-satisfydepends-dummy
Version: 0.invalid.0
Architecture: amd64
Maintainer: Debian Pbuilder Team <pbuilder-maint@lists.alioth.debian.org>
Description: Dummy package to satisfy dependencies with aptitude - created by pbuilder
 This package was created automatically by pbuilder to satisfy the
 build-dependencies of the package being currently built.
Depends: debhelper (>= 9), dh-systemd, cpio, kernel-wedge, kmod, makedumpfile, libelf-dev, libnewt-dev, libiberty-dev, rsync, libdw-dev, libpci-dev, pkg-config, flex, bison, libunwind8-dev, 
liblzma-dev, openssl, libssl-dev, libaudit-dev, bc, python-dev, gawk, libudev-dev, autoconf, automake, libtool, uuid-dev, binutils-dev, libnuma-dev, xmlto, docbook-utils, ghostscript, transf
ig, bzip2, sharutils, asciidoc, python-sphinx, python-sphinx-rtd-theme
dpkg-deb: building package 'pbuilder-satisfydepends-dummy' in '/tmp/satisfydepends-aptitude/pbuilder-satisfydepends-dummy.deb'.
Selecting previously unselected package pbuilder-satisfydepends-dummy.
(Reading database ... 12237 files and directories currently installed.)
Preparing to unpack .../pbuilder-satisfydepends-dummy.deb ...
Unpacking pbuilder-satisfydepends-dummy (0.invalid.0) ...
dpkg: pbuilder-satisfydepends-dummy: dependency problems, but configuring anyway as you requested:
 pbuilder-satisfydepends-dummy depends on debhelper (>= 9); however:
  Package debhelper is not installed.
 pbuilder-satisfydepends-dummy depends on dh-systemd; however:
  Package dh-systemd is not installed.
 pbuilder-satisfydepends-dummy depends on cpio; however:
  Package cpio is not installed.
 pbuilder-satisfydepends-dummy depends on kernel-wedge; however:
  Package kernel-wedge is not installed.
 pbuilder-satisfydepends-dummy depends on kmod; however:
  Package kmod is not installed.
 pbuilder-satisfydepends-dummy depends on makedumpfile; however:
  Package makedumpfile is not installed.
 pbuilder-satisfydepends-dummy depends on libelf-dev; however:
  Package libelf-dev is not installed.
 pbuilder-satisfydepends-dummy depends on libnewt-dev; however:
  Package libnewt-dev is not installed.
 pbuilder-satisfydepends-dummy depends on libiberty-dev; however:
  Package libiberty-dev is not installed.
 pbuilder-satis
pbuilder-satisfydepends-dummy is already installed at the requested version (0.invalid.0)
pbuilder-satisfydepends-dummy is already installed at the requested version (0.invalid.0)
The following NEW packages will be installed:
  autoconf{a} automake{a} autotools-dev{a} bc{a} binutils-dev{a} bison{a} bsdmainutils{a} cpio{a} debhelper{a} dh-strip-nondeterminism{a} file{a} flex{a} fontconfig-config{a} 
  fonts-dejavu-core{a} gawk{a} gettext{a} gettext-base{a} ghostscript{a} groff-base{a} gsfonts{a} intltool-debian{a} kernel-wedge{a} kmod{a} libarchive-zip-perl{a} libasprintf0v5{a} 
  libaudit-dev{a} libavahi-client3{a} libavahi-common-data{a} libavahi-common3{a} libbison-dev{a} libcroco3{a} libcups2{a} libcupsfilters1{a} libcupsimage2{a} libdbus-1-3{a} 
  libdw-dev{a} libdw1{a} libelf-dev{a} libelf1{a} libexpat1{a} libexpat1-dev{a} libffi6{a} libfile-stripnondeterminism-perl{a} libfl-dev{a} libfontconfig1{a} libfreetype6{a} 
  libglib2.0-0{a} libgnutls30{a} libgs9{a} libgs9-common{a} libgssapi-krb5-2{a} libhogweed4{a} libiberty-dev{a} libicu55{a} libidn11{a} libijs-0.35{a} libjbig0{a} libjbig2dec0{a} 
  libjpeg-turbo8{a} libjpeg8{a} libk5crypto3{a} libkeyutils1{a} libkrb5-3{a} libkrb5support0{a} liblcms2-2{a} liblzma-dev{a} liblzo2-2{a} libmagic1{a} libnettle6{a} libnewt-dev{a} 
  libnewt0.52{a} libnuma-dev{a} libnuma1{a} libp11-kit0{a} libpaper1{a} libpci-dev{a} libpci3{a} libpipeline1{a} libpng12-0{a} libpng12-dev{a} libpopt0{a} libpython-dev{a} 
  libpython-stdlib{a} libpython2.7{a} libpython2.7-dev{a} libpython2.7-minimal{a} libpython2.7-stdlib{a} libsigsegv2{a} libslang2{a} libslang2-dev{a} libssl-dev{a} libssl1.0.0{a} 
  libtasn1-6{a} libtiff5{a} libtimedate-perl{a} libtool{a} libudev-dev{a} libunistring0{a} libunwind-dev{a} libunwind8{a} libunwind8-dev{a} libx11-6{a} libx11-data{a} libxau6{a} 
  libxcb1{a} libxdmcp6{a} libxml2{a} libxpm4{a} m4{a} makedumpfile{a} man-db{a} mime-support{a} openssl{a} pkg-config{a} po-debconf{a} poppler-data{a} python{a} python-dev{a} 
  python-minimal{a} python2.7{a} python2.7-dev{a} python2.7-minimal{a} rsync{a} sharutils{a} transfig{a} ucf{a} uuid-dev{a} x11-common{a} zlib1g-dev{a} 
The following packages are RECOMMENDED but will NOT be installed:
  crash curl dbus kexec-tools krb5-locales libasprintf-dev libfribidi0 libgettextpo-dev libglib2.0-data libltdl-dev libmail-sendmail-perl libpaper-utils libssl-doc netpbm 
  shared-mime-info wget xdg-user-dirs xml-core 
0 packages upgraded, 129 newly installed, 0 to remove and 0 not upgraded.
Need to get 23.0 MB/74.8 MB of archives. After unpacking 234 MB will be used.
The following packages have unmet dependencies:
 pbuilder-satisfydepends-dummy : Depends: dh-systemd which is a virtual package and is not provided by any available package.

                                 Depends: xmlto which is a virtual package and is not provided by any available package.

                                 Depends: docbook-utils which is a virtual package and is not provided by any available package.

                                 Depends: asciidoc which is a virtual package and is not provided by any available package.

                                 Depends: python-sphinx which is a virtual package and is not provided by any available package.

                                 Depends: python-sphinx-rtd-theme which is a virtual package and is not provided by any available package.

Unable to resolve dependencies!  Giving up...
The following NEW packages will be installed:
  autoconf{a} automake{a} autotools-dev{a} bc{a} binutils-dev{a} bison{a} bsdmainutils{a} cpio{a} debhelper{a} dh-strip-nondeterminism{a} file{a} flex{a} fontconfig-config{a} 
  fonts-dejavu-core{a} gawk{a} gettext{a} gettext-base{a} ghostscript{a} groff-base{a} gsfonts{a} intltool-debian{a} kernel-wedge{a} kmod{a} libarchive-zip-perl{a} libasprintf0v5{a} 
  libaudit-dev{a} libavahi-client3{a} libavahi-common-data{a} libavahi-common3{a} libbison-dev{a} libcroco3{a} libcups2{a} libcupsfilters1{a} libcupsimage2{a} libdbus-1-3{a} 
  libdw-dev{a} libdw1{a} libelf-dev{a} libelf1{a} libexpat1{a} libexpat1-dev{a} libffi6{a} libfile-stripnondeterminism-perl{a} libfl-dev{a} libfontconfig1{a} libfreetype6{a} 
  libglib2.0-0{a} libgnutls30{a} libgs9{a} libgs9-common{a} libgssapi-krb5-2{a} libhogweed4{a} libiberty-dev{a} libicu55{a} libidn11{a} libijs-0.35{a} libjbig0{a} libjbig2dec0{a} 
  libjpeg-turbo8{a} libjpeg8{a} libk5crypto3{a} libkeyutils1{a} libkrb5-3{a} libkrb5support0{a} liblcms2-2{a} liblzma-dev{a} liblzo2-2{a} libmagic1{a} libnettle6{a} libnewt-dev{a} 
  libnewt0.52{a} libnuma-dev{a} libnuma1{a} libp11-kit0{a} libpaper1{a} libpci-dev{a} libpci3{a} libpipeline1{a} libpng12-0{a} libpng12-dev{a} libpopt0{a} libpython-dev{a} 
  libpython-stdlib{a} libpython2.7{a} libpython2.7-dev{a} libpython2.7-minimal{a} libpython2.7-stdlib{a} libsigsegv2{a} libslang2{a} libslang2-dev{a} libssl-dev{a} libssl1.0.0{a} 
  libtasn1-6{a} libtiff5{a} libtimedate-perl{a} libtool{a} libudev-dev{a} libunistring0{a} libunwind-dev{a} libunwind8{a} libunwind8-dev{a} libx11-6{a} libx11-data{a} libxau6{a} 
  libxcb1{a} libxdmcp6{a} libxml2{a} libxpm4{a} m4{a} makedumpfile{a} man-db{a} mime-support{a} openssl{a} pkg-config{a} po-debconf{a} poppler-data{a} python{a} python-dev{a} 
  python-minimal{a} python2.7{a} python2.7-dev{a} python2.7-minimal{a} rsync{a} sharutils{a} transfig{a} ucf{a} uuid-dev{a} x11-common{a} zlib1g-dev{a} 
The following packages are RECOMMENDED but will NOT be installed:
  crash curl dbus kexec-tools krb5-locales libasprintf-dev libfribidi0 libgettextpo-dev libglib2.0-data libltdl-dev libmail-sendmail-perl libpaper-utils libssl-doc netpbm 
  shared-mime-info wget xdg-user-dirs xml-core 
0 packages upgraded, 129 newly installed, 0 to remove and 0 not upgraded.
Need to get 23.0 MB/74.8 MB of archives. After unpacking 234 MB will be used.
Abort.
E: pbuilder-satisfydepends failed.
I: Copying back the cached apt archive contents
I: unmounting /usr/local/mydebs/ filesystem
I: unmounting dev/pts filesystem
I: unmounting run/shm filesystem
I: unmounting proc filesystem
I: cleaning the build env 
I: removing directory /var/cache/pbuilder/build/7504 and its subdirectories
```

### Debuild

> GA = General Availability
> Based in Linux Kernel v4.15

Linux Kernel v4.18 is not available through Ubuntu source repositories, at least, in our initial learning phase.

```sh
Am I missing a step to add Ubuntu APT Source repository? 
```

```sh
user@workstation:~/$ sudo apt-get install build-essential
```

```sh
user@workstation:~/starlingx/kernel/ubuntu$ sudo apt-get source linux-source-4.15.0
Reading package lists... Done
Picking 'linux-hwe' as source package instead of 'linux-source-4.15.0'
NOTICE: 'linux-hwe' packaging is maintained in the 'Git' version control system at:
git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/xenial -b hwe
Please use:
git clone git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/xenial -b hwe
to retrieve the latest (possibly unreleased) updates to the package.
Need to get 168 MB of source archives.
Get:1 http://archive.ubuntu.com/ubuntu xenial-updates/main linux-hwe 4.15.0-46.49~16.04.1 (dsc) [6 511 B]
Get:2 http://archive.ubuntu.com/ubuntu xenial-updates/main linux-hwe 4.15.0-46.49~16.04.1 (tar) [158 MB]
```

```sh
user@workstation:~/starlingx/kernel/ubuntu$ ls
linux-hwe-4.15.0  linux-hwe_4.15.0-46.49~16.04.1.diff.gz  linux-hwe_4.15.0-46.49~16.04.1.dsc  linux-hwe_4.15.0.orig.tar.gz
```

```sh
user@workstation:~/starlingx/kernel/ubuntu$ cd linux-hwe-4.15.0/
```

```sh
user@workstation:~/starlingx/kernel/ubuntu/linux-hwe-4.15.0$ ls
arch   certs    CREDITS  debian      debian.master  drivers      firmware  include  ipc     Kconfig  lib          Makefile  net     samples  security        sound  tools   usr   zfs
block  COPYING  crypto   debian.hwe  Documentation  dropped.txt  fs        init     Kbuild  kernel   MAINTAINERS  mm        README  scripts  snapcraft.yaml  spl    ubuntu  virt
```

```sh
user@workstation:~/starlingx/kernel/ubuntu/linux-hwe-4.15.0$ sudo apt-get build-dep linux-source-4.15.0                                                                                       
Reading package lists... Done
Picking 'linux-hwe' as source package instead of 'linux-source-4.15.0'
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  linux-headers-4.15.0-43 linux-headers-4.15.0-43-generic linux-image-4.15.0-43-generic linux-image-4.15.0-45-generic linux-modules-4.15.0-43-generic linux-modules-4.15.0-45-generic
  linux-modules-extra-4.15.0-43-generic linux-modules-extra-4.15.0-45-generic
Use 'sudo apt autoremove' to remove them.
The following NEW packages will be installed:
  asciidoc binutils-dev docutils-common fonts-font-awesome libaudit-dev libdw-dev libdw1 libelf-dev libiberty-dev libjs-modernizr liblzma-dev libnewt-dev libpci-dev libpng12-dev
  libslang2-dev libtool libudev-dev libunwind-dev libunwind8-dev makedumpfile python-alabaster python-docutils python-jinja2 python-markupsafe python-pygments python-roman python-sphinx
  python-sphinx-rtd-theme sphinx-common sphinx-rtd-theme-common transfig
The following packages will be upgraded:
  libudev1 udev
2 upgraded, 31 newly installed, 0 to remove and 8 not upgraded.
Need to get 9 490 kB of archives.
After this operation, 47.0 MB of additional disk space will be used.
Do you want to continue? [Y/n] 
...
```

```sh
user@workstation:~/starlingx/kernel/ubuntu/linux-hwe-4.15.0$ sudo debuild -b -uc -us
```

```sh
user@workstation:~/starlingx/kernel/ubuntu/linux-hwe-4.15.0$ ls -al ../                                                                                                                       
total 329616
drwxrwxr-x  3 user user     12288 mar 13 05:56 .
drwxrwxr-x 10 user user      4096 mar 13 04:18 ..
-rw-r--r--  1 root root    363952 mar 13 05:56 block-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    321664 mar 13 05:56 crypto-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root      4236 mar 13 05:56 fat-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     13548 mar 13 05:56 fb-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     65240 mar 13 05:56 firewire-core-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     34376 mar 13 05:56 floppy-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root   1329830 mar 13 05:56 fs-core-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    697298 mar 13 05:56 fs-secondary-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    430880 mar 13 05:56 input-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     61916 mar 13 05:56 ipmi-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    210146 mar 13 05:56 irda-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root   8866422 mar 13 05:56 kernel-image-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    387400 mar 13 05:52 linux-buildinfo-4.15.0-46-generic_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root    387436 mar 13 05:55 linux-buildinfo-4.15.0-46-lowlatency_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root    180506 mar 13 05:52 linux-cloud-tools-4.15.0-46-generic_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root    180514 mar 13 05:55 linux-cloud-tools-4.15.0-46-lowlatency_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root  11206554 mar 13 05:49 linux-headers-4.15.0-46_4.15.0-46.49~16.04.1_all.deb
-rw-r--r--  1 root root   1240962 mar 13 05:52 linux-headers-4.15.0-46-generic_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root   1241384 mar 13 05:55 linux-headers-4.15.0-46-lowlatency_4.15.0-46.49~16.04.1_amd64.deb
drwxr-xr-x 30 root root      4096 mar 13 05:50 linux-hwe-4.15.0
-rw-r--r--  1 user user   3536118 mar 13 05:57 linux-hwe_4.15.0-46.49~16.04.1_amd64.build
-rw-r--r--  1 root root     40535 mar 13 05:56 linux-hwe_4.15.0-46.49~16.04.1_amd64.changes
-rw-r--r--  1 root root  15876687 mar 13 05:55 linux-hwe_4.15.0-46.49~16.04.1_amd64.tar.gz
-rw-r--r--  1 root root  10737653 feb 15 06:18 linux-hwe_4.15.0-46.49~16.04.1.diff.gz
-rw-r--r--  1 root root      6511 feb 15 06:18 linux-hwe_4.15.0-46.49~16.04.1.dsc
-rw-r--r--  1 root root 157656459 jun 18  2018 linux-hwe_4.15.0.orig.tar.gz
-rw-r--r--  1 root root    196774 mar 13 05:49 linux-hwe-cloud-tools-4.15.0-46_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root   4203416 mar 13 05:49 linux-hwe-tools-4.15.0-46_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root       938 mar 13 05:56 linux-hwe-udebs-generic_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root   8080886 mar 13 05:50 linux-image-unsigned-4.15.0-46-generic_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root   8133492 mar 13 05:53 linux-image-unsigned-4.15.0-46-lowlatency_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root  12993868 mar 13 05:51 linux-modules-4.15.0-46-generic_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root  45400310 mar 13 05:55 linux-modules-4.15.0-46-lowlatency_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root  32710438 mar 13 05:52 linux-modules-extra-4.15.0-46-generic_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root    180620 mar 13 05:49 linux-source-4.15.0_4.15.0-46.49~16.04.1_all.deb
-rw-r--r--  1 root root    180568 mar 13 05:52 linux-tools-4.15.0-46-generic_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root    180588 mar 13 05:55 linux-tools-4.15.0-46-lowlatency_4.15.0-46.49~16.04.1_amd64.deb
-rw-r--r--  1 root root    284708 mar 13 05:56 md-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    205952 mar 13 05:56 message-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     58388 mar 13 05:56 mouse-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     18226 mar 13 05:56 multipath-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    511256 mar 13 05:56 nfs-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root   4574692 mar 13 05:56 nic-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    143616 mar 13 05:56 nic-pcmcia-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    545212 mar 13 05:56 nic-shared-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    315596 mar 13 05:56 nic-usb-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     31586 mar 13 05:56 parport-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    122080 mar 13 05:56 pata-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     63344 mar 13 05:56 pcmcia-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     66128 mar 13 05:56 pcmcia-storage-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root      8652 mar 13 05:56 plip-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     25010 mar 13 05:56 ppp-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     95334 mar 13 05:56 sata-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root   2532736 mar 13 05:56 scsi-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     92254 mar 13 05:56 serial-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     50004 mar 13 05:56 storage-core-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    139228 mar 13 05:56 usb-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root    112172 mar 13 05:56 virtio-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
-rw-r--r--  1 root root     25752 mar 13 05:56 vlan-modules-4.15.0-46-generic-di_4.15.0-46.49~16.04.1_amd64.udeb
```