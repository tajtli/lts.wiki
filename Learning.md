Welcome to the Linux Kernel LTS Wiki!

- https://wiki.ubuntu.com/KernelTeam/GitKernelBuild
- https://help.ubuntu.com/community/Kernel/Compile
- https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ CONCURRENCY_LEVEL=`getconf _NPROCESSORS_ONLN` fakeroot make-kpkg --initrd --append-to-version=-custom-hwe --overlay-dir=$HOME/ubuntu-package kernel_image kernel_headers
```

# StarlingX Ubuntu Based ISO Creation

## Source Code

Clone the stx-packaging.git source code repository:

```sh
user@workstation:~/starlingx$ git clone https://github.com/VictorRodriguez/stx-packaging.git
```

Change to stx-packaging repository:

```sh
user@workstation:~/starlingx$ cd stx-packaging
```

Checkout origin/poc_fullbuild_option_2 remote branch:

```sh
user@workstation:~/starlingx/stx-packaging$ git checkout -b origin/poc_fullbuild_option_2 origin/poc_fullbuild_option_2
```

## Setup

Run setup.sh to populate to populate the following 4 git repositories:

- autodeb
- linuxbuilder
- x.stx-upstream
- x.stx-fault

```sh
user@workstation:~/starlingx/stx-packaging$ ./setup.sh 
Cloning into 'autodeb'...
Cloning into 'linuxbuilder'...
Cloning into 'x.stx-upstream'...
Cloning into 'x.stx-fault'...
```

## Package Generation

Compile and create the existing package(s):

```sh
user@workstation:~/starlingx/stx-packaging$ make package
```

Confirm the package has been geenrated (e.g. fm-common):

```sh
user@workstation:~/starlingx/stx-packaging$ dpkg -c linuxbuilder/DEBS/fm-common-dev_0.0-1_amd64.deb 
drwxr-xr-x root/root         0 2019-03-11 08:46 ./
drwxr-xr-x root/root         0 2019-03-11 08:46 ./usr/
drwxr-xr-x root/root         0 2019-03-11 08:46 ./usr/local/
drwxr-xr-x root/root         0 2019-03-11 08:46 ./usr/local/lib/
-rw-r--r-- root/root    259848 2019-03-11 08:46 ./usr/local/lib/libfmcommon.so.1.0
drwxr-xr-x root/root         0 2019-03-11 08:46 ./usr/local/include/
-rw-r--r-- root/root       620 2019-03-11 08:46 ./usr/local/include/fmThread.h
-rw-r--r-- root/root      9067 2019-03-11 08:46 ./usr/local/include/fmAPI.h
-rw-r--r-- root/root       977 2019-03-11 08:46 ./usr/local/include/fmDbAPI.h
-rw-r--r-- root/root       315 2019-03-11 08:46 ./usr/local/include/fmConfig.h
-rw-r--r-- root/root      1567 2019-03-11 08:46 ./usr/local/include/fmLog.h
-rw-r--r-- root/root      2106 2019-03-11 08:46 ./usr/local/include/fmAlarm.h
drwxr-xr-x root/root         0 2019-03-11 08:46 ./usr/local/bin/
-rwxr-xr-x root/root     14656 2019-03-11 08:46 ./usr/local/bin/fmClientCli
-rwxr-xr-x root/root      6766 2019-03-11 08:46 ./usr/local/bin/fm_db_sync_event_suppression.py
drwxr-xr-x root/root         0 2019-03-11 08:46 ./usr/share/
drwxr-xr-x root/root         0 2019-03-11 08:46 ./usr/share/doc/
drwxr-xr-x root/root         0 2019-03-11 08:46 ./usr/share/doc/fm-common-dev/
-rw-r--r-- root/root       222 2019-03-11 08:46 ./usr/share/doc/fm-common-dev/README.Debian
-rw-r--r-- root/root     13211 2019-03-11 08:46 ./usr/share/doc/fm-common-dev/copyright
-rw-r--r-- root/root       175 2019-03-11 08:46 ./usr/share/doc/fm-common-dev/changelog.Debian.gz
drwxr-xr-x root/root         0 2019-03-11 08:46 ./opt/
drwxr-xr-x root/root         0 2019-03-11 08:46 ./opt/deploy/
drwxr-xr-x root/root         0 2019-03-11 08:46 ./opt/deploy/cgcs_doc/
-rw-r--r-- root/root      2106 2019-03-11 08:46 ./opt/deploy/cgcs_doc/fmAlarm.h
lrwxrwxrwx root/root         0 2019-03-11 08:46 ./usr/local/lib/libfmcommon.so -> libfmcommon.so.1.0
lrwxrwxrwx root/root         0 2019-03-11 08:46 ./usr/local/lib/libfmcommon.so.1 -> libfmcommon.so.1.0
```

## Ubuntu Base ISO

Download the Ubuntu base ISO image (e.g. ubuntu-16.04.6-server-amd64.iso):

```sh
user@workstation:~/starlingx/stx-packaging$ wget http://releases.ubuntu.com/16.04/ubuntu-16.04.6-server-amd64.iso
```

ISO image ubuntu-18.04.2-live-server-amd64.iso is not working

```sh
user@workstation:~/starlingx/stx-packaging$ wget http://releases.ubuntu.com/18.04.2/ubuntu-18.04.2-live-server-amd64.iso
```

## StarlingX Ubuntu Based Image Creation

Make sure the following patch is applied under linuxbuilder repository:

```sh
user@workstation:~/starlingx/stx-packaging/linuxbuilder$ git diff
diff --git a/src/create-ubuntu-iso.sh b/src/create-ubuntu-iso.sh
index 083d51b..9920552 100755
--- a/src/create-ubuntu-iso.sh
+++ b/src/create-ubuntu-iso.sh
@@ -86,7 +86,7 @@ tasksel tasksel/first multiselect Basic Ubuntu server
d-i pkgsel/update-policy select none
d-i pkgsel/updatedb boolean true
#Install extra debian packages
-d-i preseed/late_command string in-target dpkg -i$(for deb in $(ls $DEB_PATH/*.deb); do \
+d-i preseed/late_command string in-target dpkg -i$(for deb in $(ls $DEB_PATH/*.deb | sed 's|^.*/||'); do \
  printf " /media/cdrom/pool/extras/$deb";\
  done)
#Finish installation
```

Create the StarlingX Ubuntu based ISO image specifying the downloaded Ubuntu Base ISO:

```sh
user@workstation:~/starlingx/stx-packaging$ make iso ISO_TEMPLATE=ubuntu-16.04.6-server-amd64.iso
```

Check the StarlingX Ubuntu based ISO image has been created:

```sh
user@workstation:~/starlingx/stx-packaging$ ls ubuntu.iso 
ubuntu.iso
```

## Virtual Machine Setup

Create a QEMU disk:

```sh
user@workstation:~/starlingx/stx-packaging$ qemu-img create disk.img +30G
```

# Virtual Machine Launch

Launch the generated StarlingX based Ubuntu image:

```sh
user@workstation:~/starlingx/stx-packaging$ qemu-system-x86_64 -enable-kvm -machine accel=kvm -hda disk.img -boot d -cdrom ubuntu.iso -m 22640
```

Once StarlingX based Ubuntu image has been installed, remove the ISO file and launch again the virtual machine:

```sh
user@workstation:~/starlingx/stx-packaging$ qemu-system-x86_64 -enable-kvm -machine accel=kvm -hda disk.img -m 22640
```


## Debian Kernel Community

## StarlingX Maintainer

Reference

- [Build Your Own Kernel](https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel)

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ git fetch
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ git reset --hard origin/master
HEAD is now at ffdd392 UBUNTU: Ubuntu-4.15.0-45.48
```

Process Virtual

- Patch acceptance criteria

```
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ git reset --hard f162c0d5f751d06bce3ec42294498a6265453682
HEAD is now at f162c0d UBUNTU: Ubuntu-4.15.0-44.47
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ git log --pretty=oneline
f162c0d5f751d06bce3ec42294498a6265453682 UBUNTU: Ubuntu-4.15.0-44.47
b8fd44438b716a24abd4a7088b3d34a07e96f0b6 UBUNTU: link-to-tracker: update tracking bug
75d14ab81cebb99153fb11e1f32d7a9348b278a7 UBUNTU: [Packaging] update helper scripts
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ git checkout -b starlingx
Switched to a new branch 'starlingx'
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ git am 0001.patch
Applying: StarlingX: Death of Arbitrary Process Notification
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ git fetch
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ git rebase origin/master 
First, rewinding head to replay your work on top of it...
Applying: StarlingX: Death of Arbitrary Process Notification
```

```sh
a47e73bb18e1ca03031e52ca0bde63b34454b350 StarlingX: Death of Arbitrary Process Notification
ffdd392b819682b66da292cd0d13569d07a1a7c2 UBUNTU: Ubuntu-4.15.0-45.48
3de955779bdbeb331e1cc24a40ef1006996655a6 UBUNTU: link-to-tracker: update tracking bug
8cbfaf877ab81a0f72fa225e0c7bcc4fb6f62bcb UBUNTU: SAUCE: Revert "drm/i915/dp: Send DPCD ON for MST before phy_up"
```

### Steps

- [Kernel](https://wiki.debian.org/Kernel)
  - Debian Kernel
    - [How To Upgrade Kernel](https://wiki.debian.org/HowToUpgradeKernel)
  - Own Kernel
    - [How To Rebuild An Official Debian Kernel Package. ](https://kernel-team.pages.debian.net/kernel-handbook/ch-common-tasks.html#s-common-official)
    - [Building Kernel From Upstream Sources](https://wiki.debian.org/BuildingKernelFromUpstreamSources)

### Documentation

- [The Debian Kernel Handbook](https://kernel-team.pages.debian.net/kernel-handbook/)
  - [Rebuilding official Debian kernel packages](https://kernel-team.pages.debian.net/kernel-handbook/ch-common-tasks.html#s-common-official)
  - [Obsolete Debian Kernel Wiki](https://wiki.debian.org/DebianKernel)
- [Build A Debian Kernel Package](https://wiki.debian.org/BuildADebianKernelPackage)

### Links

- [Buildd](https://buildd.debian.org/)
  - [Autobuilder Network](https://www.debian.org/devel/buildd/)
- [Tracker Linux](https://tracker.debian.org/pkg/linux)
  - [Source](https://sources.debian.org/src/linux/)
  - [Debian Continuous Integration](https://ci.debian.net/)

```sh
user@workstation:~$ ls /boot/config-$(uname -r)
/boot/config-4.19.0+
```

```sh
user@workstation:~$ dpkg -l 'linux-source*'
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name                                      Version                   Architecture              Description
+++-=========================================-=========================-=========================-========================================================================================
un  linux-source                              <none>                    <none>                    (no description available)
```

## Kernels

```sh
- https://kernel.ubuntu.com/~kernel-ppa/mainline
```

# Tools

- [Kernel Team Tools](https://kernel.ubuntu.com/git/kernel-ppa/mirror/kteam-tools.git/tree/README)

Important

- [Mainline Build](https://kernel.ubuntu.com/git/kernel-ppa/mirror/kteam-tools.git/tree/mainline-build/README)

# Kernel Types

- [Kernel Git Guide](https://wiki.ubuntu.com/Kernel/Dev/KernelGitGuide)
- [Kernel Ubuntu](https://kernel.ubuntu.com/)
- [Kernel Virgin](https://kernel.ubuntu.com/git/virgin)

```sh
- git://kernel.ubuntu.com/virgin/linux.git
https://kernel.ubuntu.com/git/ubuntu/linux.git/
- https://git.launchpad.net/~ubuntu-kernel-test/ubuntu/+source/linux/+git/mainline-crack
- https://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux-meta/+git/xenial
- https://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux-meta/+git/bionic
- git://kernel.ubuntu.com/ubuntu/ubuntu-xenial.git
- git://kernel.ubuntu.com/ubuntu/ubuntu-bionic.git
- https://kernel.ubuntu.com/git/kernel-ppa/mirror/linux.git/
```

- [Git](https://kernel.ubuntu.com/git/?ofs=900)

```sh
ubuntu/ubuntu-bionic-meta.git
ubuntu/ubuntu-bionic-signed.git
ubuntu/ubuntu-bionic.git
```

- [Git](https://kernel.ubuntu.com/git/?ofs=950)

```
virgin/linux-stable.git
virgin/linux.git
virgin/testing/airlied--linux.git
virgin/testing/crack.git
virgin/testing/debloat-testing.git
virgin/testing/drm-intel.git
virgin/testing/freedesktop--drm-tip
```

# LTS Enablement Stack

- [LTS Enablement Stack](https://wiki.ubuntu.com/Kernel/LTSEnablementStack)
- [Rolling LTS Enablement Stack](https://wiki.ubuntu.com/Kernel/RollingLTSEnablementStack)
- [LTS Kernel Support Schedule](https://wiki.ubuntu.com/Kernel/Support?action=AttachFile&do=view&target=LTS+Kernel+Support+Schedule.svg)
- [Ubuntu Kernel Release Schedule](https://wiki.ubuntu.com/Kernel/Support?action=AttachFile&do=view&target=Ubuntu+Kernel+Release+Schedule.svg)
- [Ubuntu Kernel Support Schedule](https://wiki.ubuntu.com/Kernel/Support?action=AttachFile&do=view&target=Ubuntu+Kernel+Support+Schedule.svg)

Kernels:

- ga-16.04
- hwe-16.04
- hwe-16.04-edge

## General Availability (GA)

> The General Availability (GA) kernel, i.e. the most stable kernel, which does not get updated to point releases.

Meta packages names:

- linux-generic
- linux-lowlatency 

## Hardware Enablement (HWE)

> The most recent kernel released.

> The Ubuntu LTS enablement (also called HWE or Hardware Enablement) stacks provide newer kernel and X support for existing Ubuntu LTS releases. These enablement stacks can be installed manually but are also available when installing with Ubuntu LTS point release media. These newer enablement stacks are meant for desktop and server and even recommended for cloud or virtual images.

> The purpose of the HWE kernels has always intended to be used as a mechanism to deliver support for newer platforms and hardware components requiring functionality provided in a newer kernel. This has allowed Ubuntu to support customers/users with newer hardware but still under the umbrella of an LTS release. Moving to a rolling HWE stack model has no impact on delivering this newer hardware support to users in an LTS. 

Meta package names:

- linux-generic-hwe-16.04
- linux-lowlatency-hwe-16.04 

```
https://kernel.ubuntu.com/git/hwe/oem-master.git/
```

## Upstream Kernel Tree

```sh
git://kernel.ubuntu.com/ubuntu/linux.git
```

## Upstream Kernel Tree

> A mirror of Linus' tree is available from git://kernel.ubuntu.com/virgin/linux.git. 
> Does the kernel team support the mainline kernel builds? The mainline kernel builds are produced for debugging purposes and therefore come with no support. Use them at your own risk.

- [Mainline Builds](https://wiki.ubuntu.com/Kernel/MainlineBuilds)

```sh
git://kernel.ubuntu.com/virgin/linux.git
```

## Git Repo

> The kernel team has a git repo located on kernel.ubuntu.com (AKA zinc.ubuntu.com) 

```
git://kernel.ubuntu.com/ubuntu/ubuntu-bionic.git
git://kernel.ubuntu.com/ubuntu/ubuntu-bionic.git
```

## Launchpad Release

> The source for each release is maintained in its own git repository on Launchpad. By default you will have the latest version of the kernel tree, the master tree. You can switch to any previously released kernel version using the release tags. 

```
git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/disco
git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/cosmic
git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/bionic
git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/xenial
git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/trusty
git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/precise 
```

## Ubuntu Kernel Community

- [Releases](https://wiki.ubuntu.com/Releases)
- [kernel.ubuntu.com git repositories](https://kernel.ubuntu.com/git/)
- [Launchpad Ubuntu Linux Package](https://code.launchpad.net/ubuntu/+source/linux/+git)
  - [Bionic](https://code.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/bionic)
  - []()

### Steps

1. Identify Upstream Kernel from [Ubuntu Archive](https://kernel.ubuntu.com/~kernel-ppa/mainline/?C=N;O=D).
2. Choose the proper upstream kernel files. Let's say we want [Upstream Kernel v4.19.25](https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/).
3. Download upstream kernel files from the Ubuntu archive.
4. Install all upstream Kernel files.

```sh
Ok linux-headers-4.19.25-041925_4.19.25-041925.201902230535_all.deb
Fx linux-image-unsigned-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
Fx linux-image-unsigned-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb
Ok linux-headers-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
Ok linux-modules-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
Ok linux-headers-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb
Ok linux-modules-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ ls -al /lib/modules/
total 64
drwxr-xr-x 16 root root 4096 feb 25 05:24 .
drwxr-xr-x 25 root root 4096 dic 14 03:13 ..
drwxr-xr-x  5 root root 4096 nov 26 10:11 4.13.0-45-generic
drwxr-xr-x  3 root root 4096 feb 14 01:22 4.14.0-rt1+
drwxr-xr-x  3 root root 4096 nov 26 10:11 4.15.0-24-generic
drwxr-xr-x  3 root root 4096 nov 26 10:11 4.15.0-30-generic
drwxr-xr-x  3 root root 4096 nov 26 10:11 4.15.0-33-generic
drwxr-xr-x  3 root root 4096 nov 26 10:12 4.15.0-36-generic
drwxr-xr-x  2 root root 4096 ene 24 04:15 4.15.0-38-generic
drwxr-xr-x  6 root root 4096 nov 20 02:10 4.15.0-39-generic
drwxr-xr-x  6 root root 4096 dic  5 06:40 4.15.0-42-generic
drwxr-xr-x  6 root root 4096 ene 28 02:17 4.15.0-43-generic
drwxr-xr-x  3 root root 4096 feb 15 12:00 4.19.0+
drwxr-xr-x  5 root root 4096 feb 25 05:37 4.19.25-041925-generic
drwxr-xr-x  5 root root 4096 feb 25 05:37 4.19.25-041925-lowlatency
drwxr-xr-x  2 root root 4096 ene  4 03:23 4.4.0-141-generic
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ ls /lib/modules/
4.13.0-45-generic
4.15.0-24-generic
4.15.0-33-generic
4.15.0-38-generic
4.15.0-42-generic
4.19.0+
4.19.25-041925-lowlatency
4.14.0-rt1+
4.15.0-30-generic
4.15.0-36-generic
4.15.0-39-generic
4.15.0-43-generic
4.19.25-041925-generic
4.4.0-141-generic
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ ls /usr/src/
drwxr-xr-x 15 root root 4096 feb 25 05:24 .
drwxr-xr-x 13 root root 4096 dic 14 03:13 ..
drwxr-xr-x 27 root root 4096 jun 20  2018 linux-headers-4.13.0-45
drwxr-xr-x  7 root root 4096 jun 20  2018 linux-headers-4.13.0-45-generic
drwxr-xr-x 27 root root 4096 nov 14 06:24 linux-headers-4.15.0-39
drwxr-xr-x  8 root root 4096 nov 14 06:24 linux-headers-4.15.0-39-generic
drwxr-xr-x 27 root root 4096 dic  4 06:02 linux-headers-4.15.0-42
drwxr-xr-x  8 root root 4096 dic  4 06:02 linux-headers-4.15.0-42-generic
drwxr-xr-x 27 root root 4096 ene 24 04:17 linux-headers-4.15.0-43
drwxr-xr-x  8 root root 4096 ene 24 04:17 linux-headers-4.15.0-43-generic
drwxr-xr-x 24 root root 4096 feb 25 05:21 linux-headers-4.19.25-041925
drwxr-xr-x  8 root root 4096 feb 25 05:21 linux-headers-4.19.25-041925-generic
drwxr-xr-x  8 root root 4096 feb 25 05:24 linux-headers-4.19.25-041925-lowlatency
drwxr-xr-x 27 root root 4096 ene  4 03:22 linux-headers-4.4.0-141
drwxr-xr-x  7 root root 4096 ene  4 03:23 linux-headers-4.4.0-141-generic
lrwxrwxrwx  1 root root   32 may  9  2018 vboxhost-5.1.38 -> ../share/virtualbox/src/vboxhost
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/linux-headers-4.19.25-041925_4.19.25-041925.201902230535_all.deb
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/linux-headers-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/linux-image-unsigned-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/linux-modules-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ ls
linux-headers-4.19.25-041925_4.19.25-041925.201902230535_all.deb
linux-image-unsigned-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
linux-headers-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
linux-modules-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ sudo dpkg -i linux-headers-4.19.25-041925_4.19.25-041925.201902230535_all.deb 
Selecting previously unselected package linux-headers-4.19.25-041925.
(Reading database ... 384762 files and directories currently installed.)
Preparing to unpack linux-headers-4.19.25-041925_4.19.25-041925.201902230535_all.deb ...
Unpacking linux-headers-4.19.25-041925 (4.19.25-041925.201902230535) ...
Setting up linux-headers-4.19.25-041925 (4.19.25-041925.201902230535) ...
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ ls /usr/src/linux-headers-4.19.25-041925/
arch  block  certs  crypto  Documentation  drivers  firmware  fs  include  init  ipc  Kbuild  Kconfig  kernel  lib  Makefile  mm  net  samples  scripts  security  sound  tools  usr  virt
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ sudo dpkg -i linux-headers-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
(Reading database ... 413421 files and directories currently installed.)
Preparing to unpack linux-headers-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb ...
Unpacking linux-headers-4.19.25-041925-generic (4.19.25-041925.201902230535) over (4.19.25-041925.201902230535) ...
dpkg: dependency problems prevent configuration of linux-headers-4.19.25-041925-generic:
 linux-headers-4.19.25-041925-generic depends on libssl1.1 (>= 1.1.0); however:
  Package libssl1.1 is not installed.

dpkg: error processing package linux-headers-4.19.25-041925-generic (--install):
 dependency problems - leaving unconfigured
Errors were encountered while processing:
 linux-headers-4.19.25-041925-generic
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ sudo dpkg -i linux-image-unsigned-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
Selecting previously unselected package linux-image-unsigned-4.19.25-041925-generic.
(Reading database ... 413421 files and directories currently installed.)
Preparing to unpack linux-image-unsigned-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb ...
Unpacking linux-image-unsigned-4.19.25-041925-generic (4.19.25-041925.201902230535) ...
dpkg: dependency problems prevent configuration of linux-image-unsigned-4.19.25-041925-generic:
 linux-image-unsigned-4.19.25-041925-generic depends on linux-modules-4.19.25-041925-generic; however:
  Package linux-modules-4.19.25-041925-generic is not installed.

dpkg: error processing package linux-image-unsigned-4.19.25-041925-generic (--install):
 dependency problems - leaving unconfigured
Errors were encountered while processing:
 linux-image-unsigned-4.19.25-041925-generic
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ sudo dpkg -i linux-modules-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
Selecting previously unselected package linux-modules-4.19.25-041925-generic.
(Reading database ... 413425 files and directories currently installed.)
Preparing to unpack linux-modules-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb ...
Unpacking linux-modules-4.19.25-041925-generic (4.19.25-041925.201902230535) ...
Setting up linux-modules-4.19.25-041925-generic (4.19.25-041925.201902230535) ...
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/linux-headers-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ sudo dpkg -i linux-headers-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb 
Selecting previously unselected package linux-headers-4.19.25-041925-lowlatency.
(Reading database ... 419910 files and directories currently installed.)
Preparing to unpack linux-headers-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb ...
Unpacking linux-headers-4.19.25-041925-lowlatency (4.19.25-041925.201902230535) ...
dpkg: dependency problems prevent configuration of linux-headers-4.19.25-041925-lowlatency:
 linux-headers-4.19.25-041925-lowlatency depends on libssl1.1 (>= 1.1.0); however:
  Package libssl1.1 is not installed.

dpkg: error processing package linux-headers-4.19.25-041925-lowlatency (--install):
 dependency problems - leaving unconfigured
Errors were encountered while processing:
 linux-headers-4.19.25-041925-lowlatency
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/linux-image-unsigned-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ sudo dpkg -i linux-image-unsigned-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb
(Reading database ... 431511 files and directories currently installed.)
Preparing to unpack linux-image-unsigned-4.19.25-041925-generic_4.19.25-041925.201902230535_amd64.deb ...
Unpacking linux-image-unsigned-4.19.25-041925-generic (4.19.25-041925.201902230535) over (4.19.25-041925.201902230535) ...
/var/lib/dpkg/info/linux-image-unsigned-4.19.25-041925-generic.postrm ... removing pending trigger
Setting up linux-image-unsigned-4.19.25-041925-generic (4.19.25-041925.201902230535) ...
Processing triggers for linux-image-unsigned-4.19.25-041925-generic (4.19.25-041925.201902230535) ...
/etc/kernel/postinst.d/initramfs-tools:
update-initramfs: Generating /boot/initrd.img-4.19.25-041925-generic
W: Possible missing firmware /lib/firmware/i915/skl_dmc_ver1_27.bin for module i915
W: Possible missing firmware /lib/firmware/i915/kbl_dmc_ver1_04.bin for module i915
W: Possible missing firmware /lib/firmware/i915/cnl_dmc_ver1_07.bin for module i915
W: Possible missing firmware /lib/firmware/i915/kbl_guc_ver9_39.bin for module i915
W: Possible missing firmware /lib/firmware/i915/bxt_guc_ver9_29.bin for module i915
W: Possible missing firmware /lib/firmware/i915/skl_guc_ver9_33.bin for module i915
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-4.19.25-041925-generic
Found initrd image: /boot/initrd.img-4.19.25-041925-generic
Found linux image: /boot/vmlinuz-4.19.0+
Found initrd image: /boot/initrd.img-4.19.0+
Found linux image: /boot/vmlinuz-4.15.0-43-generic
Found initrd image: /boot/initrd.img-4.15.0-43-generic
Found linux image: /boot/vmlinuz-4.15.0-42-generic
Found initrd image: /boot/initrd.img-4.15.0-42-generic
Found linux image: /boot/vmlinuz-4.15.0-39-generic
Found initrd image: /boot/initrd.img-4.15.0-39-generic
Found linux image: /boot/vmlinuz-4.14.0-rt1+
Found initrd image: /boot/initrd.img-4.14.0-rt1+
Found linux image: /boot/vmlinuz-4.13.0-45-generic
Found initrd image: /boot/initrd.img-4.13.0-45-generic
Found memtest86+ image: /boot/memtest86+.elf
Found memtest86+ image: /boot/memtest86+.bin
done
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/linux-modules-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ sudo dpkg -i linux-modules-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb 
Selecting previously unselected package linux-modules-4.19.25-041925-lowlatency.
(Reading database ... 431511 files and directories currently installed.)
Preparing to unpack linux-modules-4.19.25-041925-lowlatency_4.19.25-041925.201902230535_amd64.deb ...
Unpacking linux-modules-4.19.25-041925-lowlatency (4.19.25-041925.201902230535) ...
Setting up linux-modules-4.19.25-041925-lowlatency (4.19.25-041925.201902230535) ...
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ ls /usr/src/linux-headers-4.19.25-041925*
/usr/src/linux-headers-4.19.25-041925:
arch  block  certs  crypto  Documentation  drivers  firmware  fs  include  init  ipc  Kbuild  Kconfig  kernel  lib  Makefile  mm  net  samples  scripts  security  sound  tools  usr  virt

/usr/src/linux-headers-4.19.25-041925-generic:
arch   certs   Documentation  firmware  include  ipc     Kconfig  lib       mm              net      scripts   sound  usr
block  crypto  drivers        fs        init     Kbuild  kernel   Makefile  Module.symvers  samples  security  tools  virt

/usr/src/linux-headers-4.19.25-041925-lowlatency:
arch   certs   Documentation  firmware  include  ipc     Kconfig  lib       mm              net      scripts   sound  usr
block  crypto  drivers        fs        init     Kbuild  kernel   Makefile  Module.symvers  samples  security  tools  virt
user@workstation:~/starlingx/kernel/debian/ubuntu/v4.19.25$ 
```

6. Where can I get the source for these builds? Get them

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/COMMIT
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/COMMIT
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ cat COMMIT 
v4.19.25
eb1e5b1a64ee6526a7cdb22357dcafc6ba643fbe
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ cat COMMIT
v4.19.25
eb1e5b1a64ee6526a7cdb22357dcafc6ba643fbe
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ git checkout -b v4.19.25
Switched to a new branch 'v4.19.25'
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ git checkout -b v4.19.25
Switched to a new branch 'v4.19.25'
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/0001-base-packaging.patch
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/0002-UBUNTU-SAUCE-add-vmlinux.strip-to-BOOT_TARGETS1-on-p.patch
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/0003-UBUNTU-SAUCE-tools-hv-lsvmbus-add-manual-page.patch
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/0004-debian-changelog.patch
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/0005-configs-based-on-Ubuntu-4.19.0-14.15.patch
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ git am ????-*
Applying: base packaging
.git/rebase-apply/patch:298383: trailing whitespace.
The sources may be found at most Linux ftp sites, including 
.git/rebase-apply/patch:301884: trailing whitespace.
flavours        = 
.git/rebase-apply/patch:301921: trailing whitespace.
# fashion. 
.git/rebase-apply/patch:301948: trailing whitespace.
                if grep -q -e $1\.\*dhcp $IF_FILE; then 
.git/rebase-apply/patch:302324: trailing whitespace.
UBUNTU: 
warning: squelched 23 whitespace errors
warning: 28 lines add whitespace errors.
Applying: UBUNTU: SAUCE: add vmlinux.strip to BOOT_TARGETS1 on powerpc
Applying: UBUNTU: SAUCE: tools/hv/lsvmbus -- add manual page
Applying: debian changelog
Applying: configs (based on Ubuntu-4.19.0-14.15)
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ cp /boot/config-4.15.0-43-generic .config
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ cp /boot/config-4.15.0-43-generic .config
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ make deb-pkg
...
...
make clean
/bin/bash ./scripts/package/mkdebian
  TAR     linux-5.0.0-rc8+.tar.gz```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ cp /boot/config-4.15.0-43-generic .config
```
origversion=$(dpkg-parsechangelog -SVersion |sed 's/-[^-]*$//');\
        mv linux-5.0.0-rc8+.tar.gz ../linux-5.0.0-rc8+_${origversion}.orig.tar.gz
dpkg-buildpackage -r"fakeroot -u" -a$(cat debian/arch) -i.git -us -uc
dpkg-buildpackage: source package linux-5.0.0-rc8+
dpkg-buildpackage: source version 5.0.0-rc8+-1
dpkg-buildpackage: source distribution xenial
dpkg-buildpackage: source changed by user <user@workstation>
dpkg-buildpackage: host architecture amd64
 dpkg-source -i.git --before-build mainline
dpkg-source: info: using options from mainline/debian/source/options: --diff-ignore --tar-ignore
 fakeroot -u debian/rules clean
rm -rf debian/*tmp debian/files
make clean
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ make deb-pkg
dpkg-buildpackage -r"fakeroot -u" -a$(cat debian/arch) -i.git -us -uc
dpkg-buildpackage: source package linux-5.0.0-rc8+
dpkg-buildpackage: source version 5.0.0-rc8+-1
dpkg-buildpackage: source distribution xenial
dpkg-buildpackage: source changed by user <user@workstation>
dpkg-buildpackage: host architecture amd64
 dpkg-source -i.git --before-build mainline-crack
dpkg-source: info: using options from mainline-crack/debian/source/options: --diff-ignore --tar-ignore
 fakeroot -u debian/rules clean
rm -rf debian/*tmp debian/files
make clean
 dpkg-source -i.git -b mainline-crack
dpkg-source: info: using options from mainline-crack/debian/source/options: --diff-ignore --tar-ignore
dpkg-source: info: using source format '1.0'
dpkg-source: warning: source directory 'mainline-crack' is not <sourcepackage>-<upstreamversion> 'linux-5.0.0-rc8+-5.0.0-rc8+'
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ git log
commit 3cb0ee347858f566e9a0f01e1dc1ca2647c4dd69
Author: Kernel Builder <kernel@gloin.kernel>
Date:   Sat Feb 23 05:35:54 2019 -0500

    configs (based on Ubuntu-4.19.0-14.15)
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ git log
commit 25330f8f0c34867269591122bae9bc27b19742c9
Author: Kernel Builder <kernel@gloin.kernel>
Date:   Sat Feb 23 05:35:54 2019 -0500

    configs (based on Ubuntu-4.19.0-14.15)
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ chmod a+x debian/rules
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ chmod a+x debian/scripts/*
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ 
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ chmod a+x debian/scripts/misc/*
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline$ fakeroot debian/rules binary-headers binary-generic binary-perarch
make: *** No rule to make target 'binary-headers'.  Stop.
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ chmod a+x debian/rules
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ chmod a+x debian/scripts/*
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ chmod a+x debian/scripts/misc/*
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/mainline-crack$ fakeroot debian/rules binary-headers binary-generic binary-perarch
make: *** No rule to make target 'binary-headers'.  Stop.
```

### Build Your Own Kernel [1] Failed

- [Build Your Own Kernel](https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel)

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu$ mkdir apt-source
user@workstation:~/starlingx/kernel/debian/ubuntu$ cd apt-source/
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source$ apt-get source linux-image-4.15.0-43-generic
Reading package lists... Done
Picking 'linux-signed-hwe' as source package instead of 'linux-image-4.15.0-43-generic'
Need to get 12.1 kB of source archives.
Get:1 http://archive.ubuntu.com/ubuntu xenial-updates/main linux-signed-hwe 4.15.0-45.48~16.04.1 (dsc) [1 829 B]
Get:2 http://archive.ubuntu.com/ubuntu xenial-updates/main linux-signed-hwe 4.15.0-45.48~16.04.1 (tar) [10.3 kB]
Fetched 12.1 kB in 1s (11.5 kB/s)           
gpgv: Signature made mar 29 ene 2019 11:56:16 CST using RSA key ID 70E1162B
gpgv: Can't check signature: public key not found
dpkg-source: warning: failed to verify signature on ./linux-signed-hwe_4.15.0-45.48~16.04.1.dsc
dpkg-source: info: extracting linux-signed-hwe in linux-signed-hwe-4.15.0
dpkg-source: info: unpacking linux-signed-hwe_4.15.0-45.48~16.04.1.tar.xz
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source$ ls
linux-signed-hwe-4.15.0  linux-signed-hwe_4.15.0-45.48~16.04.1.dsc  linux-signed-hwe_4.15.0-45.48~16.04.1.tar.xz
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source$ apt-get source linux-image-4.15.0-42-generic
Reading package lists... Done
Picking 'linux-signed-hwe' as source package instead of 'linux-image-4.15.0-42-generic'
Skipping already downloaded file 'linux-signed-hwe_4.15.0-45.48~16.04.1.dsc'
Skipping already downloaded file 'linux-signed-hwe_4.15.0-45.48~16.04.1.tar.xz'
Need to get 0 B of source archives.
Skipping unpack of already unpacked source in linux-signed-hwe-4.15.0
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source$ ls
linux-signed-hwe-4.15.0  linux-signed-hwe_4.15.0-45.48~16.04.1.dsc  linux-signed-hwe_4.15.0-45.48~16.04.1.tar.xz
```

/etc/apt/sources.list

```sh
deb-src http://archive.ubuntu.com/ubuntu xenial main
deb-src http://archive.ubuntu.com/ubuntu xenial-updates main
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source$ sudo apt-get build-dep linux-image-4.15.0-43-generic 
Reading package lists... Done
Picking 'linux-signed-hwe' as source package instead of 'linux-image-4.15.0-43-generic'
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages were automatically installed and are no longer required:
  linux-headers-4.15.0-39 linux-headers-4.15.0-39-generic linux-image-4.15.0-39-generic linux-modules-4.15.0-39-generic linux-modules-extra-4.15.0-39-generic
Use 'sudo apt autoremove' to remove them.
The following packages will be REMOVED:
  linux-headers-4.19.25-041925-generic linux-headers-4.19.25-041925-lowlatency
The following NEW packages will be installed:
  linux-headers-4.15.0-45 linux-headers-4.15.0-45-generic
0 upgraded, 2 newly installed, 2 to remove and 33 not upgraded.
2 not fully installed or removed.
Need to get 12.1 MB of archives.
After this operation, 63.2 MB of additional disk space will be used.
Do you want to continue? [Y/n] Y
Get:1 http://mx.archive.ubuntu.com/ubuntu xenial-updates/main amd64 linux-headers-4.15.0-45 all 4.15.0-45.48~16.04.1 [11.0 MB]
Get:2 http://mx.archive.ubuntu.com/ubuntu xenial-updates/main amd64 linux-headers-4.15.0-45-generic amd64 4.15.0-45.48~16.04.1 [1 147 kB]                                                    
Fetched 12.1 MB in 8s (1 516 kB/s)                                                                                                                                                           
(Reading database ... 437998 files and directories currently installed.)
Removing linux-headers-4.19.25-041925-generic (4.19.25-041925.201902230535) ...
Removing linux-headers-4.19.25-041925-lowlatency (4.19.25-041925.201902230535) ...
Selecting previously unselected package linux-headers-4.15.0-45.
(Reading database ... 414794 files and directories currently installed.)
Preparing to unpack .../linux-headers-4.15.0-45_4.15.0-45.48~16.04.1_all.deb ...
Unpacking linux-headers-4.15.0-45 (4.15.0-45.48~16.04.1) ...
Selecting previously unselected package linux-headers-4.15.0-45-generic.
Preparing to unpack .../linux-headers-4.15.0-45-generic_4.15.0-45.48~16.04.1_amd64.deb ...
Unpacking linux-headers-4.15.0-45-generic (4.15.0-45.48~16.04.1) ...
Setting up linux-headers-4.15.0-45 (4.15.0-45.48~16.04.1) ...
Setting up linux-headers-4.15.0-45-generic (4.15.0-45.48~16.04.1) ...
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source$ cd linux-signed-hwe-4.15.0/
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source/linux-signed-hwe-4.15.0$ chmod a+x debian/rules
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source/linux-signed-hwe-4.15.0$ chmod a+x debian/scripts/*
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source/linux-signed-hwe-4.15.0$ chmod a+x debian/scripts/misc/*
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source/linux-signed-hwe-4.15.0$ fakeroot debian/rules clean
sed <debian/control.stub >debian/control                        \
        -e "s/HEADERS/linux-headers-4.15.0-45-generic/g"                                \
        -e "s/ABI/4.15.0-45/g"                                  \
        -e "s/VERSION/4.15.0-45.48~16.04.1/g"
rm -rf ./4.15.0-45.48~16.04.1 UNSIGNED SIGNED
rm -f   debian/linux-image-*.install                            \
        debian/linux-image-*.preinst                            \
        debian/linux-image-*.prerm                              \
        debian/linux-image-*.postinst                           \
        debian/linux-image-*.postrm
rm -f   debian/kernel-signed-image-*.install
dh clean
   dh_testdir
   dh_auto_clean
   dh_clean
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source/linux-signed-hwe-4.15.0$ fakeroot debian/rules editconfigs # you need to go through each (Y, Exit, Y, Exit..) or get a complaint about config later
dh editconfigs
dh: Unknown sequence editconfigs (choose from: binary binary-arch binary-indep build build-arch build-indep clean install install-arch install-indep)
debian/rules:37: recipe for target 'editconfigs' failed
make: *** [editconfigs] Error 25
```

### Build Your Own Kernel [2]

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source$ apt-get source linux-source
Reading package lists... Done
Picking 'linux-meta' as source package instead of 'linux-source'
NOTICE: 'linux-meta' packaging is maintained in the 'Git' version control system at:
git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux-meta/+git/xenial
Please use:
git clone git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux-meta/+git/xenial
to retrieve the latest (possibly unreleased) updates to the package.
Need to get 39.8 kB of source archives.
Get:1 http://archive.ubuntu.com/ubuntu xenial-updates/main linux-meta 4.4.0.142.148 (dsc) [22.3 kB]
Get:2 http://archive.ubuntu.com/ubuntu xenial-updates/main linux-meta 4.4.0.142.148 (tar) [17.6 kB]
Fetched 39.8 kB in 1s (27.2 kB/s)     
gpgv: Signature made mié 16 ene 2019 14:58:27 CST using RSA key ID 70E1162B
gpgv: Can't check signature: public key not found
dpkg-source: warning: failed to verify signature on ./linux-meta_4.4.0.142.148.dsc
dpkg-source: info: extracting linux-meta in linux-meta-4.4.0.142.148
dpkg-source: info: unpacking linux-meta_4.4.0.142.148.tar.gz
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source$ ls
linux-meta-4.4.0.142.148      linux-meta_4.4.0.142.148.tar.gz  linux-signed-hwe_4.15.0-45.48~16.04.1.dsc
linux-meta_4.4.0.142.148.dsc  linux-signed-hwe-4.15.0          linux-signed-hwe_4.15.0-45.48~16.04.1.tar.xz
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source$ cd linux-meta-4.4.0.142.148/
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source/linux-meta-4.4.0.142.148$ chmod a+x debian/rules
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source/linux-meta-4.4.0.142.148$ chmod a+x debian/scripts/*
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source/linux-meta-4.4.0.142.148$ chmod a+x debian/scripts/misc/*
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/apt-source/linux-meta-4.4.0.142.148$ fakeroot debian/rules clean
rm -f debian/control.tmp
for i in debian/control.common debian/control.d/generic debian/control.d/generic-lpae debian/control.d/lowlatency debian/control.d/powerpc-e500mc debian/control.d/powerpc-smp debian/control.d/powerpc64-emb debian/control.d/powerpc64-smp debian/control.d/signed-generic debian/control.d/signed-lowlatency debian/control.d/transitionals debian/control.d/transitionals-lts debian/control.d/virtual; do \
        sed \
                -e 's/@SERIES@/xenial/g' \
                -e 's/@SUFFIX@//g' \
                -e 's/@kernel-abi-version@/4.4.0-142/g' \
                $i >> debian/control.tmp; \
        echo >> debian/control.tmp; \
done
rm -f debian/control
mv debian/control.tmp debian/control
dh_testdir
dh_testroot
dh_clean
```

### Bionic Kernel

- [Source Package: linux-meta (4.15.0.45.47)](https://packages.ubuntu.com/source/bionic/linux-meta)

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu$ cd bionic/
user@workstation:~/starlingx/kernel/debian/ubuntu/bionic$ 
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/bionic$ git tag -l Ubuntu-* | grep 4.15.0-4
Ubuntu-4.15.0-40.43
Ubuntu-4.15.0-41.44
Ubuntu-4.15.0-42.45
Ubuntu-4.15.0-43.46
Ubuntu-4.15.0-44.47
Ubuntu-4.15.0-45.48
Ubuntu-4.15.0-46.49
```

### Ubuntu-Xenial

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-xenial$ sudo apt install fakeroot git kernel-wedge quilt ccache flex bison libssl-dev
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu$ git clone git://kernel.ubuntu.com/ubuntu/ubuntu-$(lsb_release --codename | cut -f2).git 
Cloning into 'ubuntu-xenial'...
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-xenial$ fakeroot debian/rules clean
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-xenial$ fakeroot debian/rules genconfigs
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-xenial$ fakeroot debian/rules binary-headers binary-generic
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-xenial$ git log
commit be36fafc3373eb2825e64446652314d20f2d50a4
Author: Kleber Sacilotto de Souza <kleber.souza@canonical.com>
Date:   Wed Jan 16 17:35:07 2019 +0100

    UBUNTU: Ubuntu-4.4.0-142.168
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-xenial$ ls -ahl ../
total 69M
drwxrwxr-x 10 user user 4.0K feb 26 01:40 .
drwxrwxr-x  5 user user 4.0K feb 25 02:27 ..
-rw-r--r--  1 user user 427K feb 26 01:40 linux-cloud-tools-4.4.0-142-generic_4.4.0-142.168_amd64.deb
-rw-r--r--  1 user user  10M feb 26 01:37 linux-headers-4.4.0-142_4.4.0-142.168_all.deb
-rw-r--r--  1 user user 1.2M feb 26 01:40 linux-headers-4.4.0-142-generic_4.4.0-142.168_amd64.deb
-rw-r--r--  1 user user  22M feb 26 01:40 linux-image-4.4.0-142-generic_4.4.0-142.168_amd64.deb
-rw-r--r--  1 user user  36M feb 26 01:40 linux-image-extra-4.4.0-142-generic_4.4.0-142.168_amd64.deb
-rw-r--r--  1 user user 427K feb 26 01:40 linux-tools-4.4.0-142-generic_4.4.0-142.168_amd64.deb
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-xenial$ fakeroot debian/rules binary
/home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/linux-libc-dev/usr/include//./rdma/rdma_netlink.h
7227 blocks
mkdir /home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/linux-libc-dev/usr/include/x86_64-linux-gnu
mv /home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/linux-libc-dev/usr/include/asm /home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/linux-libc-dev/usr/include/x86_64-linux-gnu/
rm -rf /home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/tmp-headers
Debug: /home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/stamps/stamp-build-perarch
chmod 755 /home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/build/tools-perarch/tools/usb/usbip/autogen.sh
cd /home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/build/tools-perarch/tools/usb/usbip && ./autogen.sh
+ autoreconf -i -f -v
autoreconf: Entering directory `.'
autoreconf: configure.ac: not using Gettext
autoreconf: running: aclocal --force 
autoreconf: configure.ac: tracing
autoreconf: configure.ac: not using Libtool
autoreconf: running: /usr/bin/autoconf --force
autoreconf: running: /usr/bin/autoheader --force
autoreconf: running: automake --add-missing --copy --force-missing
libsrc/Makefile.am:5: error: Libtool library used but 'LIBTOOL' is undefined
libsrc/Makefile.am:5:   The usual way to define 'LIBTOOL' is to add 'LT_INIT'
libsrc/Makefile.am:5:   to 'configure.ac' and run 'aclocal' and 'autoconf' again.
libsrc/Makefile.am:5:   If 'LT_INIT' is in 'configure.ac', make sure
libsrc/Makefile.am:5:   its definition is in aclocal's search path.
autoreconf: automake failed with exit status: 1
debian/rules.d/2-binary-arch.mk:596: recipe for target '/home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/stamps/stamp-build-perarch' failed
make: *** [/home/user/starlingx/kernel/debian/ubuntu/ubuntu-xenial/debian/stamps/stamp-build-perarch] Error 1
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-xenial$ fakeroot debian/rules binary-headers binary-generic                                                                         
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-xenial$ ls -alh ../
total 69M
-rw-r--r--  1 user user 427K feb 26 07:08 linux-cloud-tools-4.4.0-142-generic_4.4.0-142.168_amd64.deb
-rw-r--r--  1 user user  10M feb 26 06:38 linux-headers-4.4.0-142_4.4.0-142.168_all.deb
-rw-r--r--  1 user user 1.2M feb 26 07:08 linux-headers-4.4.0-142-generic_4.4.0-142.168_amd64.deb
-rw-r--r--  1 user user  22M feb 26 07:08 linux-image-4.4.0-142-generic_4.4.0-142.168_amd64.deb
-rw-r--r--  1 user user  36M feb 26 07:08 linux-image-extra-4.4.0-142-generic_4.4.0-142.168_amd64.deb
-rw-r--r--  1 user user 427K feb 26 07:08 linux-tools-4.4.0-142-generic_4.4.0-142.168_amd64.deb
```

### Ubuntu-Bionic

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu$ git clone git://kernel.ubuntu.com/ubuntu/ubuntu-bionic.git 
Cloning into 'ubuntu-bionic'...
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu$ cd ubuntu-bionic
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ fakeroot debian/rules clean
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ fakeroot debian/rules binary-headers binary-generic binary-perarch
```

```sh
...
cd /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/build/tools-perarch/tools/usb/usbip && ./autogen.sh
+ autoreconf -i -f -v
autoreconf: Entering directory `.'
autoreconf: configure.ac: not using Gettext
autoreconf: running: aclocal --force 
autoreconf: configure.ac: tracing
autoreconf: configure.ac: not using Libtool
autoreconf: running: /usr/bin/autoconf --force
autoreconf: running: /usr/bin/autoheader --force
autoreconf: running: automake --add-missing --copy --force-missing
configure.ac:24: installing './compile'
configure.ac:15: installing './install-sh'
configure.ac:15: installing './missing'
libsrc/Makefile.am:6: error: Libtool library used but 'LIBTOOL' is undefined
libsrc/Makefile.am:6:   The usual way to define 'LIBTOOL' is to add 'LT_INIT'
libsrc/Makefile.am:6:   to 'configure.ac' and run 'aclocal' and 'autoconf' again.
libsrc/Makefile.am:6:   If 'LT_INIT' is in 'configure.ac', make sure
libsrc/Makefile.am:6:   its definition is in aclocal's search path.
libsrc/Makefile.am: installing './depcomp'
autoreconf: automake failed with exit status: 1
debian/rules.d/2-binary-arch.mk:620: recipe for target '/home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/stamps/stamp-build-perarch' failed
make: *** [/home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/stamps/stamp-build-perarch] Error 1
```

```sh
commit ffdd392b819682b66da292cd0d13569d07a1a7c2
Author: Stefan Bader <stefan.bader@canonical.com>
Date:   Tue Jan 29 16:39:15 2019 +0100

    UBUNTU: Ubuntu-4.15.0-45.48
    
    Signed-off-by: Stefan Bader <stefan.bader@canonical.com>
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ ls -alh ../
total 53M
drwxrwxr-x 10 user user 4.0K feb 26 02:13 .
drwxrwxr-x  5 user user 4.0K feb 25 02:27 ..
drwxrwxr-x  4 user user 4.0K feb 25 06:56 apt-source
drwxrwxr-x 30 user user 4.0K feb 25 07:45 bionic
-rw-r--r--  1 user user 374K feb 26 02:13 linux-buildinfo-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user 172K feb 26 02:13 linux-cloud-tools-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user 852K feb 26 02:13 linux-headers-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user 7.8M feb 26 02:11 linux-image-unsigned-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user  13M feb 26 02:11 linux-modules-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user  32M feb 26 02:13 linux-modules-extra-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user 172K feb 26 02:13 linux-tools-4.15.0-45-generic_4.15.0-45.48_amd64.deb
drwxrwxr-x 28 user user 4.0K feb 26 01:59 mainline
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ fakeroot debian/rules binary-headers binary-generic
```

```sh
#
# Remove all modules not in the inclusion list.
#
if [ -f debian.master/control.d/generic.inclusion-list ] ; then \
        /sbin/depmod -v -b /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-4.15.0-45-generic 4.15.0-45-generic | \
                sed -e "s@/home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-4.15.0-45-generic/lib/modules/4.15.0-45-generic/kernel/@@g" | \
                awk '{ print $1 " " $NF}' >/home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/build/build-generic/module-inclusion.depmap; \
        mkdir -p /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-extra-4.15.0-45-generic/lib/modules/4.15.0-45-generic; \
        mv /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-4.15.0-45-generic/lib/modules/4.15.0-45-generic/kernel \
                /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-extra-4.15.0-45-generic/lib/modules/4.15.0-45-generic/kernel; \
        /bin/bash -e debian/scripts/module-inclusion --master \
                /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-extra-4.15.0-45-generic/lib/modules/4.15.0-45-generic/kernel \
                /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-4.15.0-45-generic/lib/modules/4.15.0-45-generic/kernel \
                debian.master/control.d/generic.inclusion-list \
                /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/build/build-generic/module-inclusion.depmap 2>&1 | \
                        tee generic.inclusion-list.log; \
        /sbin/depmod -b /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-4.15.0-45-generic -ea -F /home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-4.15.0-45-generic/boot/System.map-4.15.0-45-generic \
                4.15.0-45-generic 2>&1 |tee generic.depmod.log; \
        if [ `grep -c 'unknown symbol' generic.depmod.log` -gt 0 ]; then \
                echo "EE: Unresolved module dependencies in base package!"; \
                exit 1; \
        fi \
fi
mv: cannot move '/home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-4.15.0-45-generic/lib/modules/4.15.0-45-generic/kernel' to '/home/user/starlingx/kernel/debian/ubuntu/ubuntu-bionic/debian/linux-modules-extra-4.15.0-45-generic/lib/modules/4.15.0-45-generic/kernel/kernel': Directory not empty
debian/rules.d/2-binary-arch.mk:123: recipe for target 'install-generic' failed
make: *** [install-generic] Error 1
```

```sh
user@workstation:~/starlingx/kernel/debian/ubuntu/ubuntu-bionic$ ls -alh ../
total 64M
-rw-r--r--  1 user user 374K feb 26 04:27 linux-buildinfo-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user 172K feb 26 04:27 linux-cloud-tools-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user  11M feb 26 03:50 linux-headers-4.15.0-45_4.15.0-45.48_all.deb
-rw-r--r--  1 user user 852K feb 26 04:27 linux-headers-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user 7.8M feb 26 04:25 linux-image-unsigned-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user  13M feb 26 04:25 linux-modules-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user  32M feb 26 04:27 linux-modules-extra-4.15.0-45-generic_4.15.0-45.48_amd64.deb
-rw-r--r--  1 user user 172K feb 26 04:27 linux-tools-4.15.0-45-generic_4.15.0-45.48_amd64.deb
```


### Documentations

- [Kernel PPA Mainline Repository](https://kernel.ubuntu.com/~kernel-ppa/mainline/)
- [Mainline Builds](https://wiki.ubuntu.com/Kernel/MainlineBuilds)

### Links

- [Kernel Version Map](http://people.canonical.com/~kernel/info/kernel-version-map.html)
  - bionic linux-oem
  - bionic linux-oracle
  - bionic linux-raspi2
  - bionic linux
  - bionic linux-aws
  - bionic linux-aws-edge
  - bionic linux-azure
  - bionic linux-fips
  - bionic linux-gcp
  - bionic linux-gcp-edge
  - bionic linux-hwe
  - bionic linux-kvm
- [Mainline v4.19.25](https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.19.25/)
- [Mainline v4.15](https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.15/)

```sh
user@workstation:~/starlingx/bacabhome$ apt-cache search linux-image | grep 4.15.0-45
linux-image-4.15.0-45-generic - Signed kernel image generic
linux-image-4.15.0-45-lowlatency - Signed kernel image lowlatency
linux-image-unsigned-4.15.0-45-generic - Linux kernel image for version 4.15.0 on 64 bit x86 SMP
linux-image-unsigned-4.15.0-45-lowlatency - Linux kernel image for version 4.15.0 on 64 bit x86 SMP
```

```sh
user@workstation:~/starlingx/kernel/debian$ apt-get source linux --download-only
```

```sh
user@workstation:~/starlingx/kernel/debian$ apt-get source linux --download-only
Reading package lists... Done
NOTICE: 'linux' packaging is maintained in the 'Git' version control system at:
git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/xenial
Please use:
git clone git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/xenial
to retrieve the latest (possibly unreleased) updates to the package.
Skipping already downloaded file 'linux_4.4.0-142.168.dsc'
Skipping already downloaded file 'linux_4.4.0.orig.tar.gz'
Skipping already downloaded file 'linux_4.4.0-142.168.diff.gz'
Need to get 0 B of source archives.
Download complete and in download only mode
```

```sh
user@workstation:~/starlingx/kernel/debian$ git clone git://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/xenial
```

```sh
$ git clone git://git.launchpad.net/~ubuntu-kernel-test/ubuntu/+source/linux/+git/mainline-crack v4.19
```
