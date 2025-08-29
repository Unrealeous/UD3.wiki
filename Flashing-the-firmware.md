## Firmware binary files
* UD3_QFN.cyacd (68-pin QFN package of the PSoC chip as used in the PSoC development kit)
* UD3_TQFP.cyacd (100-pin TQFP PSoC chip)  

Pre-built firmware binaries can be obtained [here](https://github.com/Netzpfuscher/UD3/releases).

## Choose a method for flashing
1. PSoC Creator
2. TeslaTerm
3. FiberNet

## PSoC Creator

If you have fresh boards with no firmware, you'll have to use this method first.

1. Software to flash the firmware.  The software is free from Infineon.  
You can use either [PSoC Creator](https://www.infineon.com/cms/en/design-support/tools/sdk/psoc-software/psoc-creator/?utm_source=cypress&utm_medium=referral&utm_campaign=202110_globe_en_all_integration-product_families) or [PSoC Programmer](https://www.infineon.com/cms/en/design-support/tools/programming-testing/psoc-programming-solutions/#!downloads).

2. The firmware binaries as listed in [Firmware binary files](#Firmware-binary-files)

### Building from source

If you are intending to make changes to the software or just want to be hardcore, you can build the binaries yourself.

Clone the UD3 github repo to your computer

If you want to build the source, Using PSoc Creator, open the project (Should be called UD31.cywrk)

You will see there are 4 projects (2 clones for 2 types of PSOCs).  If you are using the 100 pin PSOC, then the projects you want to build are
- UARTldr_TQFP (allows you to upgrade UD3 over using TeslaTerm/Fibernet)
- UD3_TQFP_TQFP (the main software)

Build all software in both DEBUG and RELEASE, as you might see errors if you just try in one.

Then right click on UARTldr_TQFP and set as active project.   If your programmer is already connected then press the program button (or via menu->debug->program)

3. A programmer board similar to the one included in the [CY8CKIT-059](https://www.infineon.com/cms/en/product/evaluation-boards/cy8ckit-059/) development kit.

![Alt text](./images/programmer.png "Program port on UD3")

The CY8CKIT-059 programmer splits along the performation.  You want to connect the 5 pins from the programmer to the 5 pins on the UD3 board.  They order on the UD3 board and programmer should be the same.

![Alt text](./images/programmingPort.webp "Program port on UD3")

Once you have downloaded both programs, disconnect the programmer, and connect the Serial cable to the UD3 board.

You should see the board power up, LED lights flash, and then you can connect to the board via a terminal program (eg putty)

### Troubleshooting 

If you are on windows, if your kitProg programmer is not detected, you may need to update the device driver for the programmer.

Open the windows Device Manager.  Find the device.  Ideally you want to see it as a COM port, but it might be in another list.  Hunt around for it, unplugging and plugging in might help here.

![Alt text](./images/kitprog%20device.webp "Device manager")

![Alt text](./images/kitprog%20properties.webp "Driver details for KitProg")

## Recovering from a bricked PSOC

You can program it over USB, if it's bricked
With the UART bootloader windows software from cypress.


![bootloaderhost](https://github.com/user-attachments/assets/36fcd767-e204-4c79-9d11-4b0294c43ff8)

Connect your UD3 with USB. Load the cyacd in the bootloader tool (should be installed if you have psoc creator) select the correct COM. Hit program

## TeslaTerm with FiberNet
Firmware updates can be provided to the UD3 through Teslaterm using the same connection used for normal operations. This avoids having to pull the UD3 from the coil for every update, making firmware updates "in the field" feasible.

1. Teslaterm 3.1.0 and below does not support bootloading on Fibernet connections.
2. SD card with FAT format in the FiberNet is required. FTPError 550 Can't write file is a sign of non-working SD card.
3. Connect to the UD3 and drag&drop the cyacd file from the UD3 build in UD3_???.cydsn/CortexM3/ARM_GCC_541/Release into Teslaterm.
4. Teslaterm will program the UD3 and reconnect after the update.

## FiberNet
FiberNet can be used to update firmware, in two ways
1. FiberNet can be used with PSoC Creator, without a debugger. 
* Use the [ftp.txt script](https://github.com/Netzpfuscher/UD3/tree/master/UD3_TQFP.cydsn)
* Remove the first "quit" and change the IP to your FiberNet. 
* Hit build in PSoC Creator.

2. FiberNet runs an ftp server, a SD card in the FiberNet is needed.
* You put the file on SD card and do commands 'debug fn'->'boot UD3_TQFP.cyacd' and it updates