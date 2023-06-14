This chapter shows how to cross-compile basic utilities using the newly-built cross-toolchain. Those utilities are installed into their final location, but cannot be used yet. Basic tasks still rely on the host's tools. Nevertheless, the installed libraries are used when linking.

Using the utilities will be possible in the next chapter after entering the “chroot” environment. But all the packages built in the present chapter need to be built before we do that. Therefore we cannot be independent of the host system yet.

The chroot command in Linux is used to change the root directory for a process or a set of processes. It allows you to create a contained environment with its own root directory, separate from the main system's root directory. The term "chroot" stands for "change root."

# m4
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