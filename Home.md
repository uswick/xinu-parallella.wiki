# Xinu for Paralella

This is the xinu os porting for Xilinx zynq-a9 platform (zedboard/parallella) baseboard. 


## How to build

goto top level directory
* `cd compile`
* `cd config`
* `make`
* `cd ..`
* `make PLATFORM=arm-xilinx COMPILER_ROOT=path/to/arm-none-eabi-`

## How to run
* prepare a SD card for booting Xinu

  `create/download BOOT.bin for the baseboard (This contains FSBL, bitstream (optional - for FPGA init), and secondary bootloader such as u-boot which should setup Xinu to boot from a sdcard or other flash devices like QSPI/NAND - see @boot/uEnv.txt) `

  `copy xinu.boot to SD card`


* connect a serial console/terminal emulator with baud rate 115200

  `ie:- picocom --b 115200 /dev/tty.usb1421`


* power on Zynq baseboard