### Flash drive emulation

Raspiducky can emulate a flash drive for copy files from/into it or as a way for easy configure the device and boot payload.

That behaviour can be configured editing **_/etc/raspiducky/raspiducky.conf_**

### Configuration mode

A flash drive is mounted with the configuration files exposed

     STORAGE_MODE=config

### Configuration mode

A flash drive is mounted, now you can copy from/to Raspiducky and the host computer. By default the available storage size is 100MB.

     STORAGE_MODE=disk
