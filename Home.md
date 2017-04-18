A Keyboard emulator like Rubber Ducky build over Raspberry Pi Zero W 

* [Installation](https://github.com/arrase/Raspiducky/wiki/Installation)
* [Flash Drive Emulation modes](https://github.com/arrase/Raspiducky/wiki/Flash-Drive-Emulation-modes)
* [Daemon mode](https://github.com/arrase/Raspiducky/wiki/Daemon-mode)
* [Run payload](https://github.com/arrase/Raspiducky/wiki/Run-payload)
* [Keyboard Layouts](https://github.com/arrase/Raspiducky/wiki/Keyboard-Layouts)

### Basic options

      $ raspiducky.py -h
      
      usage: raspiducky.py [-h] --payload PAYLOAD [--remote] [--address ADDRESS]

        optional arguments:
          -h, --help                      show this help message and exit
          --payload PAYLOAD, -p PAYLOAD   Path to payload file
          --remote, -r                    Run payload on remote device
          --address ADDRESS, -a ADDRESS   Remote device address