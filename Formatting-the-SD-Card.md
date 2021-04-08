# Overview
This page walks you through setting up and flashing the Yocto image onto the SD card used with the BBB for this project.

# Requirements
* SD Card
* Ubuntu
* Beaglebone Black (BBB)
* Serial-to-USB Converter

# Clearing and Formatting the SD Card
1. Delete the old partitions that remain on the SD Card
    1. Open a terminal and type `subo su`
    2. Type `fdisk -l` and note the drive letter
    3. Type `fdisk /dev/sdx` (replace x with the drive letter)
    4. Type **d** to proceed to delete a partition
    5. Type **1** to select the first partition then press *enter*
    6. Type **d** to proceed to delete another partition, if necessary. (fdisk will automatically select the second partition)
2. Create the new partition
    1. Type **n** to make a new partition
    2. Type **p** to make this partition primary then press *enter*
    3. Type **1** to make this the first partition then press *enter*
    4. Press **enter** to accept the default first sector
    5. Press **enter** to accept the default last sector
    6. Type **w** to write the new partition information to the SD card
    7. Type `umount /dev/sdx1` (replacing x with the drive letter)
3. Create the FAT filesystem
    1. Type `mkfs.vfat -F 32 /dev/sdx1` (replacing x with your SD card drive letter)

# Flashing the image to the SD Card
1. Change the working directory to `poky/build-bbb/tmp/deploy/images/beaglebone-yocto`
2. To flash the image type `sudo dd if=core-image-minimal-dev-beaglebone-yocto.wic of=/dev/sdb status=progress bs=1M `

# Validating SD Card with BBB
1. Connect a serial to USB converter between the host PC and the J1 header on the BBB

![BBB_J1_Header](https://github.com/cu-ecen-5013/final-project-armando-jp/blob/master/docs/BBB_J1_Header.PNG)

2. Insert SD card into BBB (P10)
3. Open a terminal emulator using the following specs
    * Speed: 115200 baud
    * Data: 8 bit
    * Parity: none
    * Stop bits: 1 bit
    * Flow control: none
4. Once the BBB is instantiated, the following screen should be seen

![boot-screen](https://github.com/cu-ecen-5013/final-project-armando-jp/blob/master/docs/serial-boot-screen.png)