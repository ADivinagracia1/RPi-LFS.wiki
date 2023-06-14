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
```
ln -sv bash $LFS/bin/sh
```
```
cd ..
rm -rf bash-5.2.15
```
