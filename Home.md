# Xinu for Paralella

This is the xinu os porting for Xilinx zynq-a9 platform (parallella) baseboard. 


## How to build

goto top level directory
* `cd compile`
* `cd config`
* `make`
* `cd ..`
* `make PLATFORM=arm-xilinx`


## How to run in QEMU

`qemu-system-arm -M xilinx-zynq-a9 -m 128M -nographic -cpu cortex-a9  -kernel xinu.boot`

## How to run in QEMU with GDB

### open gdb socket
`qemu-system-arm -M xilinx-zynq-a9 -m 128M -nographic -cpu cortex-a9  -kernel xinu.boot -S -gdb tcp::5556 xinu.elf`

### run gdb
`arm-none-eabi-gdb xinu.elf `

### connect gdb client
`target remote :5556`

happy debugging !