# Installation guide 

***
## arch linux on Xiaomi pad 6

*** 

### warning 

⚠️ ALL YOUR DATA WILL BE LOST!   
PROCEED WITH CAUTION!   
EXPERIMENTAL IMAGES!    
⚠️ Do not touch any partitions other than userdata and boot, or you might brick your device!  
⚠️ Read this guide completely before proceeding.   

**Note: The bootloader must be unlocked, and [ADB tools](https://developer.android.com/tools/releases/platform-tools)  must be installed   
and you need extrnal keyboard to setup arch**   

***

## Singleboot Installation
**[here](https://github.com/BrickTM-mainline/pipa/wiki/Installation-guide)**

***
# Dualboot installation
## what you need: 
[Brain](https://www.google.com/search?q=brain&oq=brain&gs_lcrp=EgZjaHJvbWUyFAgAEEUYORhDGIMBGLEDGIAEGIoFMgwIARAAGEMYgAQYigUyDAgCEC4YQxiABBiKBTIMCAMQABhDGIAEGIoFMhUIBBAuGEMYxwEYsQMY0QMYgAQYigUyDAgFEAAYQxiABBiKBTIPCAYQABhDGLEDGIAEGIoFMg0IBxAAGIMBGLEDGIAEMg0ICBAAGLEDGIAEGIoFMgcICRAAGIAE0gEIMTc4OGowajeoAgCwAgA&sourceid=chrome&ie=UTF-8)   
[pmos images](https://github.com/pipa-project/postmarketos-builds/actions/runs/15200653629/artifacts/3182146426)   
[Arch images](https://github.com/qzcs3/arch-linux-pipa/releases/tag/3.0)

## Installing pmos
reboot to bootloader and run

```
fastboot set_active b
fastboot erase dtbo
```
### Flash Images 
temperately install pmos with
```
fastboot flash boot <path to boot-xiaomi-pipa.img>
fastboot flash super <path to rootfs-xiaomi-pipa-gnome.img>
```
### boot to pmos
reboot to pmos with 
```
fastboot reboot
```
after booting up ,   
login (password is ```147147```)   
connect to wifi.    
open terminal and run. 
```shell
sudo apk update && sudo apk add gparted
```

## spliting storage

after it finishes, open gparted from app drawer 

Look for the storage partition, it should be named userdata

right click and delete userdata , make sure to only delete it and no other partition

it should say something like "free space" or "unallocated"

next , right click on it and create new partition, label and named it as "userdata" with some space subtracted for your linux. (keep it ext4)

next click on the remaining space, label and name it as "linux" (keep it ext4)

apply changes and verify them by opening and closing gparted   
## flashing android again   
finally reboot into fastboot   
flash the fastboot rom again (flash_all.sh , wipe userdata too, don't lock the bootloader), you can use [Mi Flash Tool](https://xiaomiflashtool.com/download/xiaomi-flash-tool-20220507)   
turn on android and there should be some storage gone , reserved as "system"

reboot back to fastboot 
## Installing arch-linux

```
fastboot set_active b
fastboot erase dtbo
```

Flash Arch

```
fastboot flash boot <path to arch_boot_v3_0_0.img>
fastboot flash linux <path to arch_rootfs.img>
```
reboot to arch
```
fastboot reboot
```
congratulations you have successfully setup dualboot

***

# First steps after Installation

Login as ```root```  
with password ```root```
   
## Setting up arch

after you login run  
```
pacman-key --init
pacman-key --populate archlinuxarm  
```
resize the file system using   
```
resize2fs /dev/disk/by-label/arch_rootfs
```
then run this to setup the network - user - region etc...
```
./setup.sh  
```
after it reboots, login again as the root again and run this to setup desktop environment

```
./DesktopSetup.sh
```
**Note: if you installed kde plasma you need to disable pipewire services**

after Desktop Installaition done run
```
pacman -S sudo
```

Now reboot and congrats! you have arch linux installed:)

***

**to go from arch to android, you can use [qbootctl cli](https://github.com/linux-msm/qbootctl) or [qbootctrl-gui](https://github.com/khairul169/qbootctrl-gui)**   
**to go from android to arch, you can use [boot control](https://github.com/capntrips/BootControl)**

***
# Credits

Maintained by [rmux](https://github.com/rmuxnet) and [domin746826](https://github.com/domin746826)

BRICK™ Arch Linux project for Xiaomi Pad 6