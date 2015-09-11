# Xinu for Paralella

This is the xinu os porting for Xilinx zynq-a9 platform (parallella) baseboard. 


## How to build

goto top level directory
* `cd compile`
* `cd config`
* `make`
* `cd ..`
* `make PLATFORM=arm-xilinx COMPILER_ROOT=path/to/arm-none-eabi-`

## How to run
* prepare a SD card for booting Xinu
* connect a serial console/terminal emulator
