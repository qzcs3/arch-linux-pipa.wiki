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
and you need external keyboard to setup arch**   

***

## Singleboot Installation
install arch images [here](https://github.com/qzcs3/arch-linux-pipa/releases)

```
fastboot flash boot_a boot.img   
fastboot flash boot_b boot.img   
fastboot erase dtbo_a  
fastboot erase dtbo_b  
fastboot flash userdata archroot.img  
```

[First boot](https://github.com/qzcs3/arch-linux-pipa/wiki/Installation-guide#first-steps-after-installation) 


***
# Dualboot installation
## what you need: 
[Brain](https://www.google.com/search?q=brain&oq=brain&gs_lcrp=EgZjaHJvbWUyFAgAEEUYORhDGIMBGLEDGIAEGIoFMgwIARAAGEMYgAQYigUyDAgCEC4YQxiABBiKBTIMCAMQABhDGIAEGIoFMhUIBBAuGEMYxwEYsQMY0QMYgAQYigUyDAgFEAAYQxiABBiKBTIPCAYQABhDGLEDGIAEGIoFMg0IBxAAGIMBGLEDGIAEMg0ICBAAGLEDGIAEGIoFMgcICRAAGIAE0gEIMTc4OGowajeoAgCwAgA&sourceid=chrome&ie=UTF-8)   
[pmos images](https://github.com/rifux/pipa-pmos-builds/actions/runs/16980214101/artifacts/3770826533) -  sign in to install   
[Arch images](https://github.com/qzcs3/arch-linux-pipa/releases)  

## Installing pmos
reboot to fastboot and run  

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

## splitting storage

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
fastboot flash boot <path to boot.img>
fastboot flash linux <path to archroot.img>
```
reboot to arch
```
fastboot reboot
```
congratulations you have successfully setup dualboot

***

# First steps after Installation

use a wired keyboard with a otg or the keyboard accessory 

Login as ```root```  
with password ```root```
   
## Setting up arch

to make the font bigger use  

```
setfont -d
```

resize the file system using   

```
resize2fs /dev/disk/by-label/arch_rootfs
```  


**Network Manager is pre installed
use ``` nmtui ``` to connect to your wifi**



```
pacman-key --init
pacman-key --populate archlinuxarm  
```  

A helper script is in the image and can be used to setup and install gnome

```
~/setup.sh   
```


Now wait until it finish then reboot and congrats! you have arch linux installed:)

***

## extra

### fix problems

**if you installed kde plasma or any DE that require pipewire you need to disable pipewire service to make the audio work**   

**if you got an errors while installing gnome like ``` [ERROR] Failed to install gnome or [ERROR] Failed to enable gdm ``` using  ``` setup.sh ``` script try installing it manually using**  
```
pacman -S gnome
```
wait until it's done then run
```
pacman -S gnome-extra gnome-tweaks
```
to enable gdm run  
```
systemctl enable gdm.service
systemctl start gdm.service
```


**to add Repository of Arch Linux packages for pipa Add the following code snippet to your ``` /etc/pacman.conf ```**

```
[pipa-alarm]  
SigLevel = Optional   
Server = https://maakiopus.github.io/pipa-alarm/repo/  
```


***

**to go from arch to android, you can use [qbootctl cli](https://github.com/linux-msm/qbootctl) or [qbootctrl-gui](https://github.com/khairul169/qbootctrl-gui)**   
**to go from android to arch, you can use [boot control](https://github.com/capntrips/BootControl)**

***

for support [here](https://t.me/pipa_mainline)   
[pmos build by rifux](https://github.com/rifux/pipa-pmos-builds) **used in this tutorial**

