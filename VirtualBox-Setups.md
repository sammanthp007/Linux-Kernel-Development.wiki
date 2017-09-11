# VirtualBox Setup
### To enable copy paste mode + shared directory mode
1. In `devices`, turn those features on.
2. Then, install [Guest Additions](https://askubuntu.com/questions/22743/how-do-i-install-guest-additions-in-a-virtualbox-vm/22745#22745)

### How to Resize a VirtualBox VDI or VHD File on Mac OS X
As mentioned in [this blog](http://osxdaily.com/2015/04/07/how-to-resize-a-virtualbox-vdi-or-vhd-file-on-mac-os-x/):
1. Goto VirtualBox app directory:
```
cd /Applications/VirtualBox.app/Contents/Resources/VirtualBoxVM.app/Contents/MacOS/
```
2. See details of the current vdi
```
VBoxManage showhdinfo ~/path/to/vmdrive.vdi
```
3. Resize the vdi
```
# VBoxManage modifyhd --resize [new size in MB] [/path/to/vdi]
VBoxManage modifyhd --resize 30000 ~/Documents/VM/Windows10.vdi
```
4. Verify the change
```
VBoxManage showhdinfo ~/path/to/vmdrive.vdi
```

