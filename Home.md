Build genymotion kernel

***
https://groups.google.com/forum/?hl=en#!searchin/genymotion-users/kernel|sort:relevance/genymotion-users/QodcQcIyxeY/FAV_OM4575YJ
***
$ git checkout android-goldfish-3.4  
$ export ARCH=x86  
$ export SUBARCH=x86  
$ make vbox_defconfig  
$ make  
$ cp arch/x86/boot/bzImage ~  
$ cd ~  
$ adb shell mount -t ext2 /dev/block/sda3 /mnt/shared  # /mnt/shared just because it's there  
$ adb pull /mnt/shared/kernel kernel.original          # optional but highly recommended  
$ adb push bzImage /mnt/shared/kernel  



