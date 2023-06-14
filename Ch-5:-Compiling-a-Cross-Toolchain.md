This chapter is all about the cross-compiler, building it, and creating a set of tools for it. 

Before proceeding with the rest of the book, understand and take down notes for the [preliminary chapters](https://www.linuxfromscratch.org/lfs/view/stable/partintro/introduction.html). This part of the LFS project is divided into 3 parts
1. Building a cross compiler and its associated libraries
2. Using this cross toolchain to build several utilities in a way that isolates them from the host distribution
3. Entering the chroot environment (which further improves host isolation) and constructing the remaining tools needed to build the final system

Before entering any commands, Understand the following notes:

## What is a Toolchain?
- a set of tools or utilities that converts source code to something (bin, exe) that can be executed on the target system (arm, linux, osx...)
- Compilers, linkers, assemblers, parsing, deployment are examples of toolchains

## Compiling
- process of converting source code into low-level machine code for a specific processor architecture
- compiling is a multi-stage process involving multiple tools to a binary

### Compilation Process
- file.c -[Preprocessing]-> file.i -[Compiling]-> file.s -[Assembler]-> file.o, multiple -[Linker]-> file.o, single
- Preprocessing - expands macros to organize 
- Compiling 
- Assembling
- Linking

What is a Cross Compiler?
- at type of compiler that generates machine code that can run on a **different system** than the system the compiler is running on
ex: a compiler running on a windows platform that generates code for Linux platforms

### Canadian Cross (Cross compiler example)
Suppose you writing software for Android systems. Surely, you wouldn't write and compile code on an Android device. You write code on a system-A that has the tools and the computing power. You build and write a compiler on system-A that's targeted to run on system-B, the slower Android system. Read more about it on the [ii. toolchain technical notes](https://www.linuxfromscratch.org/lfs/view/stable/partintro/toolchaintechnotes.html) chapter in the LFS book.

![Example_of_Canadian_Cross,_scheme svg](https://github.com/ADivinagracia1/RPi-LFS/assets/123853926/2621e0ec-5211-4f15-8262-93500cb2c6a0)

Understand host isolation

Note down important compilation instructions

# Installing Binutils ([Ch 5.2](https://www.linuxfromscratch.org/lfs/view/stable/chapter05/binutils-pass1.html))
The Binutils package contains a linker, an assembler, and other tools for handling object files.

Change directory to `$LFS/sources` and extract the binutils.tar using the following command
```
tar -xvf binutils-2.40.tar.xz
```
cd into the new `binutils` folder and create a separate build directory:
```
mkdir -v build
cd       build
```
Make sure that you're running everything on the `lfs` user
```
su - lfs
```
Since we're running the project on raspberry pi, we need to edit the bash_rc:
```
nano ~/.bash_rc
```
Changing the line from:
```
LFS_TGT=aarch64-lfs-linux-gnu
```
to
```
LFS_TGT=aarch64-lfs-linux-gnueabihf
```
To check, if the change occurred run the following command and check that `LFS_TGT=aarch64-lfs-linux-gnueabihf`
```
set
```
alternatively:
```
set | grep LFS_TGT
```
Install binutils:
```
time { ../configure --prefix=$LFS/tools \
             --with-sysroot=$LFS \
             --target=$LFS_TGT   \
             --disable-nls       \
             --enable-gprofng=no \
             --disable-werror && make && make install; }
```
Once binutils is successfully installed, remove the extracted file. Binutils is already in your system, so the initially extracted files just take up the limited space in your Raspberry Pi. Ensure that you are the `root` user when running this command:
```
rm -rf binutils-2.40.
```

### Linking tools (might move to different page)

Creating a symbolic link from /tools to /mnt/usb-lfs/tools allows programs and processes to access the tools directory from its usual location (/tools) while actually pointing to the tools directory on your USB drive (/mnt/usb-lfs/tools). This can be helpful if you want to keep the tools directory separate from the main system but still have it easily accessible.

To do this:
```
mkdir $LFS/tools
```
```
ln -sv $LFS/tools /
```

# Installing cross GCC ([Ch 5.2](https://www.linuxfromscratch.org/lfs/view/stable/chapter05/gcc-pass1.html))

Ensure that you are `lfs` user and located at `$LFS/sources` before running the following command
```
tar -xvf gcc-12.2.0.tar.xz
```
cd into the gcc-12.1.0 directory you had just extracted and run the following:
```
tar -xf ../mpfr-4.2.0.tar.xz
mv -v mpfr-4.2.0 mpfr
tar -xf ../gmp-6.2.1.tar.xz
mv -v gmp-6.2.1 gmp
tar -xf ../mpc-1.3.1.tar.gz
mv -v mpc-1.3.1 mpc
```
The GCC documentation recommends building GCC in a dedicated build directory
```
mkdir -v build
cd       build
```
Prepare GCC for compilation. If this command does not work, try again without the `--with..` parameters at the end
```
../configure                  \
    --target=$LFS_TGT         \
    --prefix=$LFS/tools       \
    --with-glibc-version=2.37 \
    --with-sysroot=$LFS       \
    --with-newlib             \
    --without-headers         \
    --enable-default-pie      \
    --enable-default-ssp      \
    --disable-nls             \
    --disable-shared          \
    --disable-multilib        \
    --disable-threads         \
    --disable-libatomic       \
    --disable-libgomp         \
    --disable-libquadmath     \
    --disable-libssp          \
    --disable-libvtv          \
    --disable-libstdcxx       \
    --enable-languages=c,c++ --with-arch=armv8-a+crc+simd --with-tune=cortex-a72 --with-fpu=neon-fp-armv8 --with-float=hard
```
When there are no errors that pop up in the terminal, finish up with
```
make -j4
```
and
```
make install
```
note that `-j4` flag uses up the 4 cores available in the Raspberry Pi. This way, we can at least install the package 3 times faster.

If there are errors that pop up, perform a re-install. Delete the extracted .tar file and follow the process 

On success, there is a line that reads
```
Libraries have been installed in:
   /mnt/usb-lfs/tools/libexec/gcc/aarch64-lfs-linux-gnueabihf/12.2.0

If you ever happen to want to link against installed libraries
in a given directory, LIBDIR, you must either use libtool, and
specify the full pathname of the library, or use the `-LLIBDIR'
flag during linking and do at least one of the following:
   - add LIBDIR to the `LD_LIBRARY_PATH' environment variable
     during execution
   - add LIBDIR to the `LD_RUN_PATH' environment variable
     during linking
   - use the `-Wl,-rpath -Wl,LIBDIR' linker flag
   - have your system administrator add LIBDIR to `/etc/ld.so.conf'

See any operating system documentation about shared libraries for
more information, such as the ld(1) and ld.so(8) manual pages.
```
Once gcc is successfully installed, remove the extracted file. Gcc is already in your system, so the initially extracted files just take up the limited space in your Raspberry Pi. Ensure that you are the `root` user when running this command:
```
rm -rf gcc-12.2.0
```
# Installing API Headers ([Ch 5.3](https://www.linuxfromscratch.org/lfs/view/stable/chapter05/linux-headers.html))
 
The Linux kernel needs to expose an Application Programming Interface (API) for the system's C library (Glibc in LFS) to use. This is done by way of sanitizing various C header files that are shipped in the Linux kernel source tarball.

Like previous packages:
```
tar -xvf linux-6.1.11.tar.xz
```
`cd` into the extracted folder and ensure that there are no stale files embedded in the package
```
make mrproper
```
```
make headers
```
```
find usr/include -type f ! -name '*.h' -delete
```
```
cp -rv usr/include $LFS/usr
```
Alternatively, you can install the Linux kernel from the Raspberry Pi website and get the .tar file straight from GitHub. However, I am not sure which version works the best. Do this at your own risk
https://www.raspberrypi.com/documentation/computers/linux_kernel.html
https://github.com/raspberrypi/linux/tree/rpi-6.1.y

# Installing Glibc
```
tar -xvf glibc-2.37.tar.xz
```
First, create a symbolic link for LSB compliance
```
ln -sfv ld-linux.so.3 $LFS/lib/ld-lsb.so.3
```
Check if the file exists:
```
ls -l $LFS/lib/ld-*
```
Some of the Glibc programs use the non-FHS-compliant /var/db directory to store their runtime data. Apply the following patch to make such programs store their runtime data in the FHS-compliant locations:
```
patch -Np1 -i ../glibc-2.37-fhs-1.patch
```

```
mkdir -v build
cd       build
```
Ensure that the ldconfig and sln utilities are installed into /usr/sbin:
```
echo "rootsbindir=/usr/sbin" > configparms
```
Next, prepare Glibc for compilation:
```
../configure                             \
      --prefix=/usr                      \
      --host=$LFS_TGT                    \
      --build=$(../scripts/config.guess) \
      --enable-kernel=3.2                \
      --with-headers=$LFS/usr/include    \
      libc_cv_slibdir=/usr/lib
```
You can run a regular ol' `make` command. But `time` shows us how long the build lasts, and `-j4` forces forces the Pi to use all 4 CPU cores
```
time make -j4
```
```
make DESTDIR=$LFS install
```
NOTE: DESTDIR=$LFS
The DESTDIR make variable is used by almost all packages to define the location where the package should be installed. If it is not set, it defaults to the root (/) directory. Here we specify that the package is installed in $LFS , which will become the root directory

Fix a hard coded path to the executable loader in the ldd script:
```
sed '/RTLDLIST=/s@/usr@@g' -i $LFS/usr/bin/ldd
```

```
ln -sfv ld-linux-aarch64.so.1 $LFS/lib/ld-lsb.so.3
```

check if change occurred (stored in lib):
```
ls -l $LFS/lib
```
### Testing Glibc
At this point, it is imperative to stop and ensure that the basic functions (compiling and linking) of the new toolchain are working as expected
```
echo 'int main(){}' | $LFS_TGT-gcc -xc -
readelf -l a.out | grep ld-linux
```
If done correctly, you will see:
`[Requesting program interpreter: /lib/ld-linux-aarch64.so.1]`
Remove the output file when done
```
rm -v a.out
```
Now that our cross-toolchain is complete, finalize the installation of the limits.h header. To do this, run a utility provided by the GCC developers. If the command fails, run the command as `root` user
```
$LFS/tools/libexec/gcc/$LFS_TGT/12.2.0/install-tools/mkheaders
```
Don't forget to delete the extracted folder after `cd ../..`
```
rn -rf glibc-2.37
```

# Installing Libstdc from GCC

Extract the .tar file if you don't have it on your system
```
tar -xvf gcc-12.2.0.tar.xz
```
```
mkdir -v build
cd       build
```
```
../libstdc++-v3/configure           \
    --host=$LFS_TGT                 \
    --build=$(../config.guess)      \
    --prefix=/usr                   \
    --disable-multilib              \
    --disable-nls                   \
    --disable-libstdcxx-pch         \
    --with-gxx-include-dir=/tools/$LFS_TGT/include/c++/12.2.0
```
```
time make -j4
```
```
make DESTDIR=$LFS install
```
Remove the libtool archive files because they are harmful for cross-compilation:
```
rm -v $LFS/usr/lib/lib{stdc++,stdc++fs,supc++}.la
```

### Checking libstdc++
(Check developed by ChatGPT)
```
nano test.cpp
```
Copy-paste the following code:
```
#include <iostream>
#include <string>

int main() {
    std::string message = "Hello, LFS!";
    std::cout << message << std::endl;
    return 0;
}
```
Compile:
```
g++ -o test test.cpp
```
Run:
```
./test
```
If there are no errors and the command outputs `Hello, LFS!`, then you've done everything in this chapter correctly!

Remove the test files once you're done with it
```
rm -v test test.cpp
```
