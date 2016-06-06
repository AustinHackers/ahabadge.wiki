1. Download the [Kinetis Bootloader](http://www.nxp.com/products/microcontrollers-and-processors/arm-processors/kinetis-cortex-m/kinetis-symbols-footprints-and-models/kinetis-bootloader:KBOOT). (registration required)
2. Extract that huge zip and find the `blhost` executable for your OS in the `bin` directory.
3. Boot your badge into the ROM boot-loader by holding the direction pad UP while applying power.
4. It should show up as a USB-HID device.
5. Execute:
```
blhost -u -- flash-erase-all-unsecure
blhost -u -- write-memory 0 <flash-image.bin>
```
6. Power-cycle the badge manually or:
```
blhost -u -- reset
```