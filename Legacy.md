
This page contains Legacy Software Instructions (EM1) This specifically refers to software versions 1.2.3 and prior)

## How to Clone a New Control Box Software Image

1. Connect both an empty solid state drive, and the one you wish to copy from (containing an image of the EM software), to the EM control box.
2. Insert USB flash drive that contains a linux live OS boot disk into control box 
3. Hit “F10” button to choose boot device 
4. Select the USB drive and let the live OS boot
5. Once Live OS is booted. Open a terminal. (Available under applications > accessories)
6. Type “sudo gparted” at the command prompt
7. The gparted partition manager application will open. Your disks are listed under File->devices. There will be a 3rd, smaller device listed, which is the USB drive. Select the OS image disk. This will be the one with some space already allocated. Make a note of the disk name (for example, sdb).
8. Right click the bar representing the disk’s free space, and click “copy”
9. Switch to the blank disk under File->devices.
10. Select “device->create partition table”
11. Right click the disk and click “manage flags”. Enable the boot flag.
11. Right click it and press “paste”
12. Click the green check mark to apply your changes. You’ll have to wait 10 minutes for this to complete
12. When the image has finished copying, close gparted. You may need to install grub at this point, if it’s a new SSD. Instructions for this are in an appendix of this document.
13. Shut down EM Box and remove the Image disk and the Linux boot thumb drive 
14.  The new EM box OS disk is ready to use. Install new Data collection drive and power on the EM control box 

## Preparing a Data Disk for Use

1. Connect the data disk to a Linux computer (An EM control box will suffice, in which case log into the “ecotrust” account. If using an EM control box, you should also stop it from recording data before you proceed.)
2. If the data disk has been used before ensure the data on it has been archived before proceeding.
3. Type “ sudo gparted ”.
4. Select your data disk from “ File > devices ”.
5. Select “Device->create partition table”
6. Right click the disk and format it to the “ext3” file system. Apply the operations by clicking the green check mark.


## Install Grub
```                                    
cd /mnt

sudo mount /dev/sdb1 tmp

sudo grub-install /dev/sdb –root-directory=/mnt/tmp
```

