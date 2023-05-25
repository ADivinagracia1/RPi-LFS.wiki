# Packages and Patches

Ensure that you are working on the new environment variable $LFS
```
mkdir -v $LFS/sources
```

Make this directory writable and sticky. “Sticky” means that even if multiple users have write permission on a directory, only the owner of a file can delete the file within a sticky directory. The following command will enable the write and sticky modes:
```
chmod -v a+wt $LFS/sources
```

Write the command:
```
wget https://www.linuxfromscratch.org/lfs/view/stable/wget-list-sysv
```
Then, run this command
```
wget --input-file=wget-list-sysv --continue --directory-prefix=$LFS/sources
```
These files contain textfiles that a program can read. You do not need to know what all of them do. Understand that these files need to be complied into binaries so that the computer can understand and interact with them. Compiling these packages is the main process that the Linux from scratch operating system goes through. This is why the LFS project can exist in the first place. This is what existing Linux distributions go through.

Similarly, the LFS book asks us to download [md5sums](https://www.linuxfromscratch.org/lfs/view/stable/md5sums)
```
wget https://www.linuxfromscratch.org/lfs/view/stable/md5sums
```
run these following commands
```
pushd $LFS/sources
  md5sum -c md5sums
popd
```

From here, the contents of chapter 4 provides a really good reference
* [Add lfs user](https://www.linuxfromscratch.org/lfs/view/stable/chapter04/addinguser.html)
* [Setting up the environment](https://www.linuxfromscratch.org/lfs/view/stable/chapter04/settingenvironment.html)

A good footnote is defining the Standard build unit ([SBU, Ch4.5](https://www.linuxfromscratch.org/lfs/view/stable/chapter04/aboutsbus.html)). It explains how the LFS book measures the time it takes to build a package. Since the LFS project can be done in multiple systems, this is one way to measure how big a package is and how long it would take to download. The first package: binutis, will always be measured as 1SBU.

Note that you want to test that a package is properly installed. Thus, the LFS book provides some instructions about the [test suites (Ch4.6)](https://www.linuxfromscratch.org/lfs/view/stable/chapter04/abouttestsuites.html) that each package might have. Running the test suite every time a package is finished installing is good practice.

===============================================================================
### Linking tools (might move to different page)

Creating a symbolic link from /tools to /mnt/usb-lfs/tools allows programs and processes to access the tools directory from its usual location (/tools) while actually pointing to the tools directory on your USB drive (/mnt/usb-lfs/tools). This can be helpful if you want to keep the tools directory separate from the main system but still have it easily accessible.

To do this:
```
mkdir $LFS/tools
```
```
ln -sv $LFS/tools /
```






