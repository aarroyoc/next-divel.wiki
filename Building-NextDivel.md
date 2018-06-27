Build NextDivel it's so easy. At the moment you'll need:
* gcc (c, c++ and assembler)
* binutils
* ld
* cmake

Optionally you can use:
* grub-mkrescue (ISO image)
* qemu-system-i386 (test it)
* doxygen (build documentation)

The recommended operating system is Debian or Ubuntu, but should work on another OS if it has the correct tools.

**The steps are easy**

Get a copy of NextDivel
```sh
git clone http://github.com/AdrianArroyoCalle/next-divel
cd next-divel
```
Configure NextDivel
```sh
mkdir build && cd build
cmake ..
```
Builds and installs the system to next
```sh
make DESTDIR=next install
```
Builds the ISO image
```sh
chmod +x iso.sh
./iso.sh
```
Runs the ISO on QEMU
```sh
qemu-system-i386 nextdivel.iso
```## 