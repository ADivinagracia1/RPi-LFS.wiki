This chapter shows how to cross-compile basic utilities using the newly-built cross-toolchain. Those utilities are installed into their final location, but cannot be used yet. Basic tasks still rely on the host's tools. Nevertheless, the installed libraries are used when linking.

Using the utilities will be possible in the next chapter after entering the “chroot” environment. But all the packages built in the present chapter need to be built before we do that. Therefore we cannot be independent of the host system yet.

The chroot command in Linux is used to change the root directory for a process or a set of processes. It allows you to create a contained environment with its own root directory, separate from the main system's root directory. The term "chroot" stands for "change root."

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