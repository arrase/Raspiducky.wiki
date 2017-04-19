Raspiducky can emulate a flash drive for copy files from/into it or as a way for easy configure the device and boot payload.

That behaviour can be configured editing **_/etc/raspiducky/raspiducky.conf_**

### Configuration mode

A flash drive is mounted with the configuration files exposed

     STORAGE_MODE=config

### Flash Drive mode

A flash drive is mounted, now you can copy from/to Raspiducky and the host computer. By default the available storage size is 100MB.

     STORAGE_MODE=disk

For resize Flash drive:

     FLASH_DISK_SIZE=1000000 # 1GB
     STORAGE_FILE=/var/lib/raspiducky/usbdisk.img
     sudo rm $STORAGE_FILE
     sudo dd if=/dev/zero of=$STORAGE_FILE bs=1024 count=$FLASH_DISK_SIZE 
     sudo mkfs.vfat $STORAGE_FILE

### Disable emulation

     STORAGE_MODE=none