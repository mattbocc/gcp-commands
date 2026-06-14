# Mounting HDD to Virtual Machine

### Create Mounting Location

```bash

(base) matthew_landagentai@land-audit-tooling-data-transf:~$ sudo mkdir /mnt/data

```

### Locate disk to be attached

```bash
(base) matthew_landagentai@land-audit-tooling-data-transf:/mnt/data$ lsblk
NAME    MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0     7:0    0    74M  1 loop /snap/core22/2411
loop1     7:1    0  66.8M  1 loop /snap/core24/1643
loop2     7:2    0  48.4M  1 loop /snap/snapd/26382
loop3     7:3    0   342M  1 loop /snap/google-cloud-cli/465
loop4     7:4    0 341.8M  1 loop /snap/google-cloud-cli/463
loop5     7:5    0  49.3M  1 loop /snap/snapd/26865
sda       8:0    0    50G  0 disk 
├─sda1    8:1    0  48.9G  0 part /
├─sda13   8:13   0  1023M  0 part /boot
├─sda14   8:14   0     4M  0 part 
└─sda15   8:15   0   106M  0 part /boot/efi
sdb       8:16   0   2.4T  0 disk <-- DISK WE NEED TO MOUNT
```

### Format Disk (ONLY NEEDS TO BE DONE IF THE DISK IS NOT ALREADY FORMATTED, IF ALREADY FORMATTED THIS STEP WILL WIPE ALL DATA ON THE DISK)

```bash
PLEASE DO NOT DO THIS IF DISK IS ALREADY FORMATTED
(base) matthew_landagentai@land-audit-tooling-data-transf:/mnt/data$ sudo mkfs.ext4 -F /dev/sdb
```

### Mount Discovered disk to Newly Created Mount Location

```bash
(base) matthew_landagentai@land-audit-tooling-data-transf:~$ sudo mount /dev/sdb /mnt/data
```

### Verify Disk is Mounted

```bash

(base) matthew_landagentai@land-audit-tooling-data-transf:~$ ls /mnt/data 
landagent-data  landagent-tools  lost+found  results

(base) matthew_landagentai@land-audit-tooling-data-transf:~$ df -l -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        48G  9.6G   38G  21% /
tmpfs           3.9G     0  3.9G   0% /dev/shm
tmpfs           1.6G  996K  1.6G   1% /run
efivarfs        256K   32K  220K  13% /sys/firmware/efi/efivars
tmpfs           3.9G     0  3.9G   0% /tmp
none            1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none            1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
/dev/sda13      989M  159M  763M  18% /boot
/dev/sda15      105M  6.3M   99M   7% /boot/efi
none            1.0M     0  1.0M   0% /run/credentials/systemd-networkd.service
none            1.0M     0  1.0M   0% /run/credentials/serial-getty@ttyS0.service
none            1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs           794M  8.0K  794M   1% /run/user/1001
/dev/sdb        2.4T  2.2T  130G  95% /mnt/data
```
