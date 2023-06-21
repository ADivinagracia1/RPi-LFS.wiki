This chapter focuses on building the remaining temporary tools on the host system. Now, all circular dependancies have been resolved, we can create an isolated environment called a "chroot." The chroot environment allows us to work on our Linux system without affecting the host operating system. But for the chroot environment to work, it needs to communicate with the running kernel of the host system.

The use of Virtual Kernel File Systems ensures proper communication with the host system. You can verify if they are mounted by running the `findmnt` command. You will work as the root user until entering the chroot environment, where all subsequent commands are executed within the isolated environment. It's crucial to exercise caution to avoid unintended consequences

I have to explicitly state that this chapter needs to be run as the `root` user. That can be achieved by running
```
su 
```
The password you set for your root user is `root`

# Prepping the Virtual File System

Currently, the whole directory hierarchy in $LFS is owned by the user lfs, a user that exists only on the host system. This means that the directories under `$LFS` are owned under a user ID without a corresponding account. The fix is to change the ownership of `$LFS/*` to the `root` user


The following directories are owned by the *root user*
```
chown -R root:root $LFS/{usr,lib,var,etc,bin,sbin,tools}
```

Applications running in userspace utilize various file systems created by the kernel to communicate with the kernel itself. These file systems are virtual. The content of these file systems resides in memory. These file systems must be mounted in the $LFS directory tree so the applications can find them in the chroot environment.

Begin by creating the directories on which these virtual file systems will be mounted:
```
mkdir -pv $LFS/{dev,proc,sys,run}
```

### Mounting and Populating /dev

Running `ls -l /dev` will show you the existing devices on the host system. As expected, `ls -l $LFS/dev` will show no devices on it since we haven't touched `$LFS/dev`.

During a normal boot of an LFS system, the kernel automatically mounts the `devtmpfs` file system on the `/dev` directory; the kernel creates device nodes on that virtual file system during the boot process.

A host-agnostic way to populate the $LFS/dev directory is by bind mounting the host system's /dev directory. A bind mount is a special type of mount that makes a directory subtree or a file visible at some other location.
```
mount -v --bind /dev $LFS/dev
```

### Mounting Virtual Kernel File Systems

```
mount -v --bind /dev/pts $LFS/dev/pts
mount -vt proc proc $LFS/proc
mount -vt sysfs sysfs $LFS/sys
mount -vt tmpfs tmpfs $LFS/run
```

# Entering Chroot Environment

Currently, `ls -l /` will show the contents of the root of the host system (Raspbian Lite). Chroot will essentially direct the root directory `/` in a directory of our choice: `$LFS`

Display the bash_profile of the lfs user (note: found in the host system)
```
cat /home/lfs/.bashrc
```
export CFLAGS="-02 -p

```
chroot "$LFS" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(lfs chroot) \u:\w\$ ' \
    PATH=/usr/bin:/usr/sbin     \
    CFLAGS="-02 -pipe -march=armv8-a+crc+simd -mtune=cortex-a72 -mfpu=neon-fp-armv8 -mfloat-abi=hard" \
    CXXFLAGS="${CFLAGS}" \
    MAKEFLAGS="-j4"      \
    /bin/bash --login
```

At this point, your terminal will have the `(lfs chroot)` tag. It is important that all the commands throughout the remainder of this chapter and the following chapters are run from within the chroot environment


### **IMPORTANT:** 
If the Raspberry Pi gets reset or disconnected, the *above three* commands need to be run again since these are temporary variables

# Creating Directories and Essential Files
```
mkdir -pv /{boot,home,mnt,opt,srv}
```
```
mkdir -pv /etc/{opt,sysconfig}
mkdir -pv /lib/firmware
mkdir -pv /media/{floppy,cdrom}
mkdir -pv /usr/{,local/}{include,src}
mkdir -pv /usr/local/{bin,lib,sbin}
mkdir -pv /usr/{,local/}share/{color,dict,doc,info,locale,man}
mkdir -pv /usr/{,local/}share/{misc,terminfo,zoneinfo}
mkdir -pv /usr/{,local/}share/man/man{1..8}
mkdir -pv /var/{cache,local,log,mail,opt,spool}
mkdir -pv /var/lib/{color,misc,locate}

ln -sfv /run /var/run
ln -sfv /run/lock /var/lock

install -dv -m 0750 /root
install -dv -m 1777 /tmp /var/tmp
```

To satisfy utilities that expect to find /etc/mtab, create the following symbolic link:
```
ln -sv /proc/self/mounts /etc/mtab
```
```
cat > /etc/hosts << EOF
127.0.0.1  localhost $(hostname)
::1        localhost
EOF
```
Create the /etc/passwd file by running the following command. A password can be set later
```
cat > /etc/passwd << "EOF"
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/dev/null:/usr/bin/false
daemon:x:6:6:Daemon User:/dev/null:/usr/bin/false
messagebus:x:18:18:D-Bus Message Daemon User:/run/dbus:/usr/bin/false
uuidd:x:80:80:UUID Generation Daemon User:/dev/null:/usr/bin/false
nobody:x:65534:65534:Unprivileged User:/dev/null:/usr/bin/false
EOF
```
Create the /etc/group file by running the following command:
```
cat > /etc/group << "EOF"
root:x:0:
bin:x:1:daemon
sys:x:2:
kmem:x:3:
tape:x:4:
tty:x:5:
daemon:x:6:
floppy:x:7:
disk:x:8:
lp:x:9:
dialout:x:10:
audio:x:11:
video:x:12:
utmp:x:13:
usb:x:14:
cdrom:x:15:
adm:x:16:
messagebus:x:18:
input:x:24:
mail:x:34:
kvm:x:61:
uuidd:x:80:
wheel:x:97:
users:x:999:
nogroup:x:65534:
EOF
```
Some tests in [Chapter 8](https://www.linuxfromscratch.org/lfs/view/stable/chapter08/chapter08.html) need a regular user. We add this user here and delete this account at the end of that chapter.
```
echo "tester:x:101:101::/home/tester:/bin/bash" >> /etc/passwd
echo "tester:x:101:" >> /etc/group
install -o tester -d /home/tester
```
To remove the “I have no name!” prompt, start a new shell. Since the /etc/passwd and /etc/group files have been created, user name and group name resolution will now work
```
exec /usr/bin/bash --login
```

```
touch /var/log/{btmp,lastlog,faillog,wtmp}
chgrp -v utmp /var/log/lastlog
chmod -v 664  /var/log/lastlog
chmod -v 600  /var/log/btmp
```

# Installing 
at this point cd into the `/sources` directory and start installing
```
cd /sources
```
## Gcc
For some reason, version 11.3 of LFS does not include this chapter. However, the package after this, gettext, needs a c interpreter 

```

```

## Gettext 
The Gettext package contains utilities for internationalization and localization. These allow programs to be compiled with NLS (Native Language Support), enabling them to output messages in the user's native language.

In other words: its the language program

```
tar -xvf gettext-0.21.1.tar.gz
cd gettext-0.21.1
```
```
./configure --disable-shared
```