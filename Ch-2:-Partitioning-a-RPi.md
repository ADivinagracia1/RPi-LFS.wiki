Chapter 2.2 deals with installing the packages needed for the project. For a raspberry pi, you would need to run the following:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install bison gawk m4 texinfo
```

# Partitioning a Raspberry Pi
https://upload.wikimedia.org/wikipedia/commons/0/07/GUID_Partition_Table_Scheme.svg

https://www.raspberrypi-spy.co.uk/2014/05/how-to-mount-a-usb-flash-disk-on-the-raspberry-pi/

[Chapter 2.4](https://www.linuxfromscratch.org/lfs/view/stable/chapter02/creatingpartition.html) talks about partitioning your SD card. Here are the steps I took to partitioning mine. You will need to create a partition on a separate USB drive. Modifying the partition on the host machine (in this case, Raspian) would cause problems since it houses the OS you're developing on. 

Plug in your USB drive onto the Pi. To look at the available drives on the Pi, run
```
sudo fdisk -l
```
The information corresponding to the USB drive should look like
```
Disk /dev/sda: 58.59 GiB, 62914560000 bytes, 122880000 sectors
Disk model: Flash Disk
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 4E46B040-143C-03B3-10AC-91130FC5EC00
```

### 1. Allocate space for the partition using `fdisk`
```
sudo fdisk /dev/sda
```
On the `fdisk` api, run the following commands
```
Command (m for help): n
Partition number (1-128, default 1): {leave empty}
First sector (34-122879966, default 2048): {leave empty}
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-122879966, default 122879966): +30G
this should make a new partition named `/dev/sda1`
```

### 2. Create a file system on the partition
```
sudo mkfs -v -t ext4 /dev/sda1
```
At this point, you have partitioned a USB Drive on `/dev/sda1` and made an ext4 file system on it. Now, you need to [mount the USB drive onto the Pi](https://www.raspberrypi-spy.co.uk/2014/05/how-to-mount-a-usb-flash-disk-on-the-raspberry-pi/)

### 3. Find the UUID (unique ID) of the device
```
ls -l /dev/disk/by-uuid/
```
Should show something like:
```
lrwxrwxrwx 1 root root 10 May 19 01:12 79a9511d-9148-4591-bd9f-212636f6a787 -> ../../sda1
```
In this case, the UUID of the USB drive is `79a9511d-9148-4591-bd9f-212636f6a787`

### 4. Create a mount point. First, make the directory to place the partition
```
sudo mkdir /mnt/usb-lfs
```

### 5. Manually mount the USB drive
```
sudo mount -t ext4 /dev/sda1 /mnt/usb-lfs
```
```
sudo mount -a
```
### 6. Automatically mount the USB drive
```
sudo nano /etc/fstab
```
add the following line in the very bottom of the file
```
UUID=79a9511d-9148-4591-bd9f-212636f6a787 /mnt/usb-lfs ext4 defaults 0 0
```

At this point, you are able to reboot and the partition will be automatically mounted to `/dev/sda1`

Useful commands:
Find the file system type and UUID:
```
sudo blkid /dev/sda1
```

Check if partition is properly mounted by looking for `/dev/sda1` when running:
```
mount
```

# Setting the Environment Variables
From here, you can continue [Chapter 2.4](https://www.linuxfromscratch.org/lfs/view/stable/chapter02/creatingfilesystem.html) of Linux from scratch

Define an environment variable for `LFS` so that it would be be easily accessible in future chapters. To ensure that the $LFS environment variable is defined every time you boot up the system, run the following:
```
sudo nano /etc/environment
```
Write the following onto the environment file
```
LFS=/mnt/usb-lfs
```

To manually define the environment variable, the command is:
```
export LFS=/mnt/usb-lfs
```

Note that you can check if `LFS` is defined by writing
```
cat $LFS
```

