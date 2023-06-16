This chapter shows how to cross-compile basic utilities using the newly-built cross-toolchain. Those utilities are installed into their final location, but cannot be used yet. Basic tasks still rely on the host's tools. Nevertheless, the installed libraries are used when linking.

Using the utilities will be possible in the next chapter after entering the “chroot” environment. But all the packages built in the present chapter need to be built before we do that. Therefore we cannot be independent of the host system yet.

The chroot command in Linux is used to change the root directory for a process or a set of processes. It allows you to create a contained environment with its own root directory, separate from the main system's root directory. The term "chroot" stands for "change root."

## Note: 
You should check the contents of these files in the mounted directory below. More than the description, it can show you the exact files that are used in each package. 
```
$LFS/sources
```
Though, you will need to unzip the package and use `tar -xvf ___.tar.gz`

Notice that I stopped writing to remove the unzip/untar'd folders. Those folders are stored in the usb drive `$LFS`. You have a lot of storage in it anyway, so dont even sweat LMAO. 64GB

# M4
The M4 package contains a macro processor.
```
tar -xvf m4-1.4.19.tar.xz
cd m4-1.4.19
```
```
./configure --prefix=/usr   \
            --host=$LFS_TGT \
            --build=$(build-aux/config.guess)
```
```
make
```
```
make DESTDIR=$LFS install
```
remove everything when finished
```
cd ..
rm -r m4-1.4.19
```

# Ncurses
The Ncurses package contains libraries for terminal-independent handling of character screens.

Ensure `gawk` is installed by writing `dpkg -s gawk`
```
tar -xvf ncurses-6.4.tar.gz
cd ncurses-6.4
```
```
sed -i s/mawk// configure
```
```
mkdir build
pushd build
  ../configure
  make -C include
  make -C progs tic
popd
```
```
./configure --prefix=/usr                \
            --host=$LFS_TGT              \
            --build=$(./config.guess)    \
            --mandir=/usr/share/man      \
            --with-manpage-format=normal \
            --with-shared                \
            --without-normal             \
            --with-cxx-shared            \
            --without-debug              \
            --without-ada                \
            --disable-stripping          \
            --enable-widec
```
```
make
```
```
make DESTDIR=$LFS TIC_PATH=$(pwd)/build/progs/tic install
echo "INPUT(-lncursesw)" > $LFS/usr/lib/libncurses.soc
```
```
cd ..
rm -rf ncurses-6.4
```

# Bash
The Bash package contains the Bourne-Again Shell
```
tar -xvf bash-5.2.15.tar.gz
cd bash-5.2.15
```
```
./configure --prefix=/usr                      \
            --build=$(sh support/config.guess) \
            --host=$LFS_TGT                    \
            --without-bash-malloc
```
```
make
```
```
make DESTDIR=$LFS install
```
Make a link for the programs that use sh for a shell:
```
ln -sv bash $LFS/bin/sh
```
```
cd ..
rm -rf bash-5.2.15
```
# Coreutils
The Coreutils package contains the basic utility programs needed by every operating system.
```
tar -xvf coreutils-9.1.tar.xz
cd coreutils-9.1
```
```
./configure --prefix=/usr                     \
            --host=$LFS_TGT                   \
            --build=$(build-aux/config.guess) \
            --enable-install-program=hostname \
            --enable-no-install-program=kill,uptime
```
```
make
```
```
make DESTDIR=$LFS install
```
```
mv -v $LFS/usr/bin/chroot              $LFS/usr/sbin
mkdir -pv $LFS/usr/share/man/man8
mv -v $LFS/usr/share/man/man1/chroot.1 $LFS/usr/share/man/man8/chroot.8
sed -i 's/"1"/"8"/'                    $LFS/usr/share/man/man8/chroot.8
```
```
cd ..
rm -rf coreutils-9.1
```
# Diffutils
The Diffutils package contains programs that show the differences between files or directories.
```
tar -xvf diffutils-3.9.tar.xz
cd diffutils-3.9
```
```
./configure --prefix=/usr --host=$LFS_TGT
```
```
make
```
```
make DESTDIR=$LFS install
```
```
cd ..
rm -rf diffutils-3.9 
```

# File
The File package contains a utility for determining the type of a given file or files.
```
tar -xvf file-5.44.tar.xz
cd file-5.44
```
```
mkdir build
pushd build
  ../configure --disable-bzlib      \
               --disable-libseccomp \
               --disable-xzlib      \
               --disable-zlib
  make
popd
```
```
./configure --prefix=/usr --host=$LFS_TGT --build=$(./config.guess)
```
```
make FILE_COMPILE=$(pwd)/build/src/file
```
```
make DESTDIR=$LFS install
```
Remove this because its harmful for installation
```
rm -v $LFS/usr/lib/libmagic.la
```
```
cd ..
rm -rf file-5.44 
```
# Findutils

The Findutils package contains programs to find files. Programs are provided to search through all the files in a directory tree and to create, maintain, and search a database (often faster than the recursive find, but unreliable unless the database has been updated recently). Findutils also supplies the xargs program, which can be used to run a specified command on each file selected by a search.

```
tar -xvf findutils-4.9.0.tar.xz
cd findutils-4.9.0
```
```
./configure --prefix=/usr                   \
            --localstatedir=/var/lib/locate \
            --host=$LFS_TGT                 \
            --build=$(build-aux/config.guess)
```
```
make
```
```
make DESTDIR=$LFS install
```
```
cd ..
rm -rf findutils-4.9.0.tar.xz
```

# Gawk
The Gawk package contains programs for manipulating text files.

```
tar -xvf  gawk-5.2.1.tar.xz
cd gawk-5.2.1
```
List of tools for ls
```
ABOUT-NLS    NEWS.0	 awkgram.y     configure.ac  floatmagic.h  main.c      protos.h
AUTHORS      NEWS.1	 awklib        custom.h      gawkapi.c	   missing_d   re.c
COPYING      POSIX.STD	 build-aux     debug.c	     gawkapi.h	   mpfr.c      replace.c
ChangeLog    README	 builtin.c     doc	     gawkbug.in    msg.c       str_array.c
ChangeLog.0  README_d	 cint_array.c  eval.c	     gawkmisc.c    node.c      support
ChangeLog.1  TODO	 cmd.h	       ext.c	     gettext.h	   nonposix.h  symbol.c
INSTALL      aclocal.m4  command.c     extension     int_array.c   pc	       test
Makefile.am  array.c	 command.y     extras	     interpret.h   po	       version.c
Makefile.in  awk.h	 configh.in    field.c	     io.c	   posix       vms
NEWS	     awkgram.c	 configure     floatcomp.c   m4		   profile.c
```
```
sed -i 's/extras//' Makefile.in
```
```
./configure --prefix=/usr   \
            --host=$LFS_TGT \
            --build=$(build-aux/config.guess)
```
```
make
```
```
make DESTDIR=$LFS install
```
```
cd ..
rm -rf gawk-5.2.1
```

# Grep
The Grep package contains programs for searching through the contents of files.
```
tar -xvf grep-3.8.tar.xz
cd grep-3.8
```
```
./configure --prefix=/usr   \
            --host=$LFS_TGT
```
```
make
```
```
make DESTDIR=$LFS install
```
```
cd ..
rm -rf grep-3.8
```

# Gzip
The Gzip package contains programs for compressing and decompressing files.

```
tar -xvf gzip-1.12.tar.xz
cd gzip-1.12.tar.xz
```
```
./configure --prefix=/usr --host=$LFS_TGT
```
```
make
```
```
make DESTDIR=$LFS install
```
cd ..
rm -rf rm -rf gzip-1.12
```

# Make
The Make package contains a program for controlling the generation of executables and other non-source files of a package from source files.

(its the program you've been using over and over and over in this chapter)

```
tar -xvf make-4.4.tar.gz
cd make-4.4
```
```
sed -e '/ifdef SIGPIPE/,+2 d' \
    -e '/undef  FATAL_SIG/i FATAL_SIG (SIGPIPE);' \
    -i src/main.c
```
```
./configure --prefix=/usr   \
            --without-guile \
            --host=$LFS_TGT \
            --build=$(build-aux/config.guess)
```
```
make
```
```
make DESTDIR=$LFS install
```
```
cd ..
rm -rf make-4.4
```

# Patch
The Patch package contains a program for modifying or creating files by applying a “patch” file typically created by the diff program.

```
tar -xvf patch-2.7.6.tar.gz
cd patch-2.7.6
```
LS --> you should 
AUTHORS		GNUmakefile  Makefile.in  aclocal.m4  config.h	     configure	   maint.mk   stamp-h1
COPYING		INSTALL      NEWS	  bootstrap   config.hin     configure.ac  patch.man  tests
ChangeLog	Makefile     README	  build-aux   config.log     lib	   pc
ChangeLog-2011	Makefile.am  TODO	  cfg.mk      config.status  m4		   src

```
./configure --prefix=/usr   \
            --host=$LFS_TGT \
            --build=$(build-aux/config.guess)
```
make
```
```
make DESTDIR=$LFS install
```

```
cd ..
rm -rf patch-2.7.6
```

# Sed 
The Sed package contains a stream editor.

... whatever this is, i probably dont not that important

```
tar -xvf sed-4.9.tar.gz
```
```
./configure --prefix=/usr   \
            --host=$LFS_TGT
```

```
make
```
```
make DESTDIR=$LFS install
```

# Tar

WIDELY IMPORTANT! Give's the heckin ability to zip and unzip files

The Tar package provides the ability to create tar archives as well as perform various other kinds of archive manipulation. Tar can be used on previously created archives to extract files, to store additional files, or to update or list files which were already stored.


like burh, you're using it HERE!
```
tar -xvf tar-1.34.tar.gz
cd tar
```
```
./configure --prefix=/usr                     \
            --host=$LFS_TGT                   \
            --build=$(build-aux/config.guess)
```
```
make
```
```
make DESTDIR=$LFS install
```

# Xz

its like tar, but for gz instead? apparently xz correlates to gz? and tar.gz is what the file is called. But i guess the tar command uses gz as an requirement?

The Xz package contains programs for compressing and decompressing files. It provides capabilities for the lzma and the newer xz compression formats. Compressing text files with xz yields a better compression percentage than with the traditional gzip or bzip2 commands.

```
tar -xvf xz-5.4.1.tar.gz
cd xz-5.4.1
```
```
./configure --prefix=/usr                     \
            --host=$LFS_TGT                   \
            --build=$(build-aux/config.guess) \
            --disable-static                  \
            --docdir=/usr/share/doc/xz-5.4.1
```
```
make
```
```
make DESTDIR=$LFS install
```
Okay, remove this one though, cause its harmful and would cause problems... i guess you need to check and know if you can or cant
```
cd ..
rm -rf xz-5.4.1
```

# Binutils part 2

very necesary for running C programs. Recall that programs go to the compiler-->Linker-->app (.exe)

The Binutils package contains a linker, an assembler, and other tools for handling object files.

```
tar -xvf sed binutils-2.40.tar.gz
cd binutils-2.40
```

```
sed '6009s/$add_dir//' -i ltmain.sh
```
```
mkdir -v build
cd       build
```
```
../configure                   \
    --prefix=/usr              \
    --build=$(../config.guess) \
    --host=$LFS_TGT            \
    --disable-nls              \
    --enable-shared            \
    --enable-gprofng=no        \
    --disable-werror           \
    --enable-64-bit-bfd
```
```
make
```
```
make DESTDIR=$LFS install
```
```
rm -v $LFS/usr/lib/lib{bfd,ctf,ctf-nobfd,opcodes}.{a,la}
```

# Gcc part 2
This one is 4.6 SBU of build time so you need to keep things running. Who would expect? its a compiler, for c and c++. Actually insane dude.

The GCC package contains the GNU compiler collection, which includes the C and C++ compilers.

```
tar -xvf gcc-12.2.0.tar.gz
cd gcc-12.2.0
```
```
tar -xf ../mpfr-4.2.0.tar.xz
mv -v mpfr-4.2.0 mpfr
tar -xf ../gmp-6.2.1.tar.xz
mv -v gmp-6.2.1 gmp
tar -xf ../mpc-1.3.1.tar.gz
mv -v mpc-1.3.1 mpc
```
This will do nothing, cause you're working on a Raspberry Pi, not an x86 machine. The Pi uses ARM64
```
case $(uname -m) in
  x86_64)
    sed -e '/m64=/s/lib64/lib/' -i.orig gcc/config/i386/t-linux64
  ;;
esac
```
```
sed '/thread_header =/s/@.*@/gthr-posix.h/' \
    -i libgcc/Makefile.in libstdc++-v3/include/Makefile.in
```
```
mkdir -v build
cd       build
```
```
../configure                                       \
    --build=$(../config.guess)                     \
    --host=$LFS_TGT                                \
    --target=$LFS_TGT                              \
    LDFLAGS_FOR_TARGET=-L$PWD/$LFS_TGT/libgcc      \
    --prefix=/usr                                  \
    --with-build-sysroot=$LFS                      \
    --enable-default-pie                           \
    --enable-default-ssp                           \
    --disable-nls                                  \
    --disable-multilib                             \
    --disable-libatomic                            \
    --disable-libgomp                              \
    --disable-libquadmath                          \
    --disable-libssp                               \
    --disable-libvtv                               \
    --enable-languages=c,c++
```
```
make
```

```
make DESTDIR=$LFS install
```
As a finishing touch, create a utility symlink. Many programs and scripts run cc instead of gcc
```
ln -sv gcc $LFS/usr/bin/cc
```
```
cd ..
rm -rf gcc-12.2.0
```