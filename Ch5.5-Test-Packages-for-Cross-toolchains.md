The following packages aren't explicitly required in the book, however, they are a part of the list of packages that were initially installed in chapter 2. These packages are used to support tests for gcc and binutils. 

# tcl core

```
tar -xvf tcl8.6.13-src.tar.gz
cd tcl8.6.13
```

install the package in the tools directory
```
./configure --prefix=/tools
```
^ This doesnt work, figure out why