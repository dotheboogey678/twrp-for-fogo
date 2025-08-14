# twrp-for-fogo
this is a build for twrp for the device, moto g 5g 2024/fogo
# the steps to flash it
push boot.img to the /data folder
go into fastboot on your device and type in "fastboot boot boot.img"
one twrp has loaded up, if your phone has a pin or pasword twrp may ask you to type it in so do that
go into advanced, install recovery ramdisk, and select the boot.img you just pushed
swipe to install, and reboot on when its done,
to make sure that twrp is working and bootable go into the fastboot menu on your phone, scroll till you see recovery menu and enter it
if you see twrp is booting then it works.
# if there are simpler steps to flashing then make a pull request and ill review it.