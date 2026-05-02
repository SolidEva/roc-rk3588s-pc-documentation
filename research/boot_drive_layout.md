# dumps


```
Disk /dev/mmcblk0: 116.48 GiB, 125069950976 bytes, 244277248 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 73987B6B-4974-4C94-A3E8-58AB2EB7A946

Device            Start       End   Sectors   Size Type
/dev/mmcblk0p1    16384     32767     16384     8M unknown
/dev/mmcblk0p2    32768     40959      8192     4M unknown
/dev/mmcblk0p3    40960    565247    524288   256M unknown
/dev/mmcblk0p4   565248    827391    262144   128M unknown
/dev/mmcblk0p5   827392    892927     65536    32M unknown
/dev/mmcblk0p6   892928  13475839  12582912     6G unknown
/dev/mmcblk0p7 13475840 244277214 230801375 110.1G unknown
```


```
root@solidsnake-build:~# gdisk -l /dev/mmcblk0
GPT fdisk (gdisk) version 1.0.8

The protective MBR's 0xEE partition is oversized! Auto-repairing.

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.
Disk /dev/mmcblk0: 244277248 sectors, 116.5 GiB
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): 73987B6B-4974-4C94-A3E8-58AB2EB7A946
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 244277214
Partitions will be aligned on 2048-sector boundaries
Total free space is 16350 sectors (8.0 MiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1           16384           32767   8.0 MiB     FFFF  uboot
   2           32768           40959   4.0 MiB     FFFF  misc
   3           40960          565247   256.0 MiB   FFFF  boot
   4          565248          827391   128.0 MiB   FFFF  recovery
   5          827392          892927   32.0 MiB    FFFF  backup
   6          892928        13475839   6.0 GiB     FFFF  rootfs
   7        13475840       244277214   110.1 GiB   FFFF  userdata
```

TODO:
- dump the uboot partition
- dump the boot partition
