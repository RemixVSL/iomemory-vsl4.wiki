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

If you had 4 slow spinning-rust devices (HDD) and a Fusion-IO card, you could partition the card with ceph-volume to act as a dedicated WAL/DB device, or you could have ceph consume all of it as fast SSD storage.

### Proxmox deployment 
Note that in Proxmox, their tooling does not support /dev/fio* devices, so if you wanted to use fio as a DB/WAL device but had no OSDs created, you would need to create a single temporary OSD via the GUI so to it generates a new keyring pair, then you should be able to run `ceph-volume`. After successfully running `ceph-volume` to create all of your OSDs, you can delete the original OSD from the GUI and re-create it using the CLI using `ceph-volume` again.

### Format the card with 4K sectors:
`fio-detach /dev/fct0`
`fio-format /dev/fct0 -s 4K`
`fio-attach /dev/fct0`

### Using as a block device in ceph:
`ceph-volume lvm create --bluestore --data /dev/fioa`

### Using as a dedicated DB/WAL device:
`ceph-volume lvm create --bluestore --data /dev/sdX --block.db /dev/fioa`

## Support
Please join Discord [iomemory-vsl4](https://discord.gg/TeWPbfM) or create an Issue.
