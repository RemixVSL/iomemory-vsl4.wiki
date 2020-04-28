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
fio-detach /dev/fct0
fio-format /dev/fct0 -s 4K
fio-attach /dev/fct0

### Using as a block device in ceph:
`ceph-volume lvm create --bluestore --data /dev/fioa`

### Using as a dedicated DB/WAL device:
`ceph-volume lvm create --bluestore --data /dev/sdX --block.db /dev/fioa`

## Support
Please join Discord [iomemory-vsl4](https://discord.gg/TeWPbfM) or create an Issue.
