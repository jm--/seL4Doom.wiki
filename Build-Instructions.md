# Preliminary Build Instructions

1) Install `repo` and all prerequisites as described here http://sel4.systems/Download/

2) Install additional prerequisites:
* GRUB - boot loader (we use the tool `grub-mkrescue`)
* xorriso - ISO image manipulation
* At least one DOOM WAD file (a main IWAD resource file)

If you use `apt`, then for example:
```
apt-get install  ... some GRUB packages;  not sure which ones ... 
apt-get install xorriso
apt-get install doom-wad-shareware
```

3) Download and build the source code (kernel, libraries, seL4Doom).
```
mkdir seL4Doom
cd seL4Doom
repo init -u ssh://git@github.com/jm--/seL4Doom.git -b manifest
repo sync
make doom_defconfig
make menuconfig
```
Using the menu: 
* Go to the seL4Doom application and verify the absolute file name of your WAD file (default is: /usr/share/games/doom/doom1.wad)
* Go to the kernel "Boot options" and set the graphics resolution you want to use; make sure the color depth is set to 32bpp. If you ran `make doom_defconfig` (the previous step), then the default is 640x400. 

```
make
```
If all goes well, then this creates a bootable ISO cd-rom image in the ./images folder.
```
make run
```
Runs QEMU with a VM booting the above created ISO image. The virtual serial port is redirected to stdout. You should see GRUB starting the kernel in graphics mode. Then you should see a green/blue splash screen for a second; then DOOM. Check the output of the serial port (i.e. the output in terminal you typed "make run") for debug and status information.

4) Have fun playing DOOM on seL4!

____
I will improve the above instructions ASAP... Please do let me know if you have any questions!
