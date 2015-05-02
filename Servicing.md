
Also see the [Servicing Checklist](https://github.com/Ecotrust-Canada/em-control-box/wiki/Servicing-Checklist)

# Administration
From the user interface, and hit ctrl-alt-f1 to enter the administration prompt.
At any time, hit ctrl-alt-f2 to go back to the user interface.

## The EM Command
The "em" command is an administration interface, documented [here](EM Command)

## Inspecting disks
To see if all the disks are there with "fdisk -l". Each disk is identified by a device ID, such as /dev/sda, /dev/sdb, or /dev/sdc

## How To Update A Control Box Software Image

Download an image. For example: em-2.2.12.bz

In the office:
* Format a USB drive to FAT32
* Copy em-x.y.z file you downloaded to the USB (in this case em-2.2.5)
* Safe eject
 
Then on the boat:
* Insert USB into box
* Open the shell (ctrl-alt-f1) and sign in
* `mkdir /tmp/usb`
* Determine the drive name of the USB.
if data drive, USB is sdc1
if no data drive, USB is probably sdb1.
You can run `fdisk -l` to see all the disk names.
 
`mount /dev/sdc1 /tmp/usb`
 
* systemctl start boot.mount
* Then, to install the new image : `em upgrade /tmp/usb/em-2.2.5`
* For the Elog you need to add the harvester username and password to em.conf like so. The username can be anything. Password must be their EVTR password. This was done because it’s pretty insecure to store NOAA’s entire password database on every box.
 
* then turn off box, pull USB, turn on box.
* Select the new image : rapidly keep pressing down arrow key until you get GRUB menu, then pick the new version; this now becomes the default image
* Navigate to the Elog and sign in using the creds you set above. Go to the settings page and enter the operator permit number, names, and vessel permit numbers. it’s good to also set the harvester’s gear presets for them. You can create a test trip for training, and delete it afterwards with the drop down at the top of the trip page.

## Adjusting the Screen Resolution

```
ln -sf /etc/X11/monitor-eonon.conf /var/em/xorg-monitor.conf
```

## How to Change IPs on a Running Box

```
ip route del default via 10.10.40.254
-or- ip route del default
ip addr del 10.10.40.87 dev eth0
ip addr add <ip address>/24 dev eth0
ip route add default via <gateway ip>/24
```


# Troubleshooting

## "Using OS Disk" error message

If the OS drive is full, that means the system's been running with no data drive.

When possible, it's best to avoid letting it get like that, because in some cases it might be hard to recover. Whenever the system reads "using OS disk" (or is red for any reason) it needs to be fixed because it can lead to further problems.

Before cleaning up the OS drive, install a data drive and ensure it's recording there.

The system has two data recording locations, /var/em/data is the version on the OS drive, and /mnt/data is the DATA drive.

If you don't care about the data, you can delete data in the folder /var/em/data/ ie)
```
rm -rf /var/em/data/*
```
Be careful to enter the above command exactly, as deviations of it could cause issues. If you need to keep the data from the OS disk, just move everything to the data drive. ie)
```
mv /var/em/data/* /mnt/data/
```

## Camera Output Is Blank

Camera video does not show up in UI.

1. hit ctrl-alt-backspace to reset the UI.
2. ensure the camera, switch and computer are powered on and connected. Their network ports should all be blinking wherever plugged in.
3. ensure camera's connected. In the command line type:

ping 1.1.1.1

If it says the camera is "Unreachable", there's a networking issue (ie, not physically connected, bad cable, not powered on, etc.)

To reset the EM service:
systemctl restart em-rec.service