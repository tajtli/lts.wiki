# StarlingX Ubuntu Based ISO Creation

- [Source Code](#source-code)
- [Setup](#setup)
- [Package Generation](#package-generation)
- [Ubuntu Base ISO](#ubunut-base-iso)
- [StarlingX Ubuntu Based Image Creation](#starlingX-ubuntu-based-image-creation)
- [Virtual Machine Setup](#virtual-machine-setup)
- [Virtual Machine Launch](#virtual-machine-launch)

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

## Virtual Machine Launch

Launch the generated StarlingX based Ubuntu image, select the following options:

- Language: English
- Installation Options: Install Custom Ubuntu Server

Installation of fm-common is failing due to missing packages:

```sh
user@workstation:~/starlingx/stx-packaging$ qemu-system-x86_64 -enable-kvm -machine accel=kvm -hda disk.img -boot d -cdrom ubuntu.iso -m 22640
```

Once StarlingX based Ubuntu image has been installed, remove the ISO file and launch again the virtual machine:

```sh
user@workstation:~/starlingx/stx-packaging$ qemu-system-x86_64 -enable-kvm -machine accel=kvm -hda disk.img -m 22640
```