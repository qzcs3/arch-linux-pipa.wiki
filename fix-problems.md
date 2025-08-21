# fix problems

**if you got an errors while installing gnome like ``` [ERROR] Failed to install gnome ``` or ``` [ERROR] Failed to enable gdm ``` using  ``` setup.sh ``` script try installing it manually using**  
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