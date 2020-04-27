# Welcome to the iomemory-vsl4 wiki!

The iomemory-vsl4 driver is meant for v4.x devices. For iomemory v3/x device drivers please go here [iomemory-vsl](https://github.com/snuf/iomemory-vsl).. The changes to the iomemory v4 driver are somewhat interchangeable with the iomemory v3 driver sometimes....

## Releases
Releases are tagged, and should be checked out by their tag. The release tags
follow Linux Kernel versions. E.g. v5.6.0 (Danger Noodle) will work on all 5.x
kernels that are 5.6 and lower, but is not guaranteed to work on 5.7.
| Tag | Codename |
| --- | --- |
| v5.6.1 | Danger Noodle |

## Ceph deployment
One good use of a Fusion-IO device would be to put the Block.db on a partition to
use it as NVME-like storage. Here's the basic steps to get a Ceph node with a 
Fusion-IO card running:

If you had 4 slow HDD and a Fusion-IO, you can partition the card with each partition being 4%
the size of the slower storage.

### Format the card:
```fio-detach /dev/fct0
fio-format /dev/fct0 -s 4K
fio-attach /dev/fct0```

### Create the block devices:
vgcreate ceph-block-0 /dev/sdd
vgcreate ceph-block-1 /dev/sde
vgcreate ceph-block-2 /dev/sdf
vgcreate ceph-block-3 /dev/sdg

### Create the logical partitions:
lvcreate -l 100%FREE -n block-0 ceph-block-0
lvcreate -l 100%FREE -n block-1 ceph-block-1
lvcreate -l 100%FREE -n block-2 ceph-block-2
lvcreate -l 100%FREE -n block-3 ceph-block-3

### Create the Block.db partitions on the Fusion-IO card:
vgcreate ceph-db-0 /dev/fioa
lvcreate -L 50GB -n db-0 ceph-db-0
lvcreate -L 50GB -n db-1 ceph-db-0
lvcreate -L 50GB -n db-2 ceph-db-0
lvcreate -L 50GB -n db-3 ceph-db-0

### Create the ceph volumes:
ceph-volume lvm create --bluestore --data ceph-block-0/block-0 --block.db ceph-db-0/db-0 
ceph-volume lvm create --bluestore --data ceph-block-1/block-1 --block.db ceph-db-0/db-1 
ceph-volume lvm create --bluestore --data ceph-block-2/block-2 --block.db ceph-db-0/db-2 
ceph-volume lvm create --bluestore --data ceph-block-3/block-3 --block.db ceph-db-0/db-3

## Support
Please join Discord [iomemory-vsl4](https://discord.gg/TeWPbfM) or create an Issue.
