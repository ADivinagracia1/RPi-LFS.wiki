This chapter focuses on building the remaining temporary tools on the host system. Now, all circular dependancies have been resolved, we can create an isolated environment called a "chroot." The chroot environment allows us to work on our Linux system without affecting the host operating system. But for the chroot environment to work, it needs to communicate with the running kernel of the host system.

The use of Virtual Kernel File Systems ensures proper communication with the host system. You can verify if they are mounted by running the `findmnt` command. You will work as the root user until entering the chroot environment, where all subsequent commands are executed within the isolated environment. It's crucial to exercise caution to avoid unintended consequences

I have to explicitly state that this chapter needs to be run as the `root` user. That can be achieved by running
```
su 
```
The password you set for your root user is `root`

# Prepping the Virtual File System

Currently, the whole directory hierarchy in $LFS is owned by the user lfs, a user that exists only on the host system. This means that the directories under `$LFS` are owned under a user ID without a corresponding account. The fix is to change the ownership of `$LFS/*` to the `root` user

```
chown -R root:root $LFS/{usr,lib,var,etc,bin,sbin,tools}
```

Applications running in userspace utilize various file systems created by the kernel to communicate with the kernel itself. These file systems are virtual. The content of these file systems resides in memory. These file systems must be mounted in the $LFS directory tree so the applications can find them in the chroot environment.

Begin by creating the directories on which these virtual file systems will be mounted:
```
mkdir -pv $LFS/{dev,proc,sys,run}
```