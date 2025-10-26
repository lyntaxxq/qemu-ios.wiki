## About this page
This page explains how to run the emulator.

## **Run the emulator**
You can run the emulator with using this command:
./arm-softmmu/qemu-system-arm -M iPod-Touch,bootrom=<path to bootrom>,nand=<path to NAND directory>,nor=<path to NOR directory> -serial mon:stdio -cpu max -m 2G -d unimp

Note: Increasing memory doesn't speeds up the VM.