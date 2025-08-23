# error while installing gnome using the script

if you got an errors while installing gnome like ``` [ERROR] Failed to install gnome ``` or ``` [ERROR] Failed to enable gdm ``` using  ``` setup.sh ``` script try installing it manually using  
```
pacman -S gnome
```
wait until it's done then run
```
pacman -S gnome-extra gnome-tweaks gdm
```
to enable gdm run  
```
systemctl enable gdm.service
systemctl start gdm.service
```

# audio is not working

**if you installed kde plasma or any DE that require pipewire you need to disable pipewire service to make the audio work**  

or you can fix pipewire
```
sudo pacman -S pipewire pipewire-pulse 
```  
reboot  
after rebooting add the folowing [51-pipa.conf](https://github.com/timoxa0/pipa-fedora-support/blob/main/pipa-sound-conf/51-pipa.conf) to ``` /usr/share/wireplumber/wireplumber.conf.d/ ```
