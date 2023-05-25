Before proceeding with the rest of the book, understand and take down notes for the [preliminary chapters](https://www.linuxfromscratch.org/lfs/view/stable/partintro/introduction.html). This part of the LFS project is divided into 3 parts
1. Building a cross compiler and its associated libraries
2. Using this cross toolchain to build several utilities in a way that isolates them from the host distribution
3. Entering the chroot environment (which further improves host isolation) and constructing the remaining tools needed to build the final system

Before entering any commands, answer the following

What is a Toolchain?

What is a Cross Compiler?

What is a cross toolchain?

Understand host isolation

# Installing Binutils ([Ch 5.2](https://www.linuxfromscratch.org/lfs/view/stable/chapter05/binutils-pass1.html))
The Binutils package contains a linker, an assembler, and other tools for handling object files.





### Linking tools (might move to different page)

Creating a symbolic link from /tools to /mnt/usb-lfs/tools allows programs and processes to access the tools directory from its usual location (/tools) while actually pointing to the tools directory on your USB drive (/mnt/usb-lfs/tools). This can be helpful if you want to keep the tools directory separate from the main system but still have it easily accessible.

To do this:
```
mkdir $LFS/tools
```
```
ln -sv $LFS/tools /
```

