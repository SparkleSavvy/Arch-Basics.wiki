# Installing Arch Linux with manual marking
First, after booting into Live Arch Linux, you should go to `cfdisk` and create the following partitions on a free partition or disk with the following types:
- One partition with type EFI and size from 1 GB to 2 GB
- The second main partition of your Arch Linux should preferably be 64 GB with type Linux File system.
Next, apply all changes for each partition using write on the bottom panel and type yes.
Then you can exit cfdisk.

After that, we start using commands.
mkfs is the command responsible for creating a file system on a partition or disk.
Specifically, we only need the following commands for installation:
`mkfs.ext4` for the main partition and
`mkfs.fat -F32` for the boot partition.
So, let's say your disk is sda, then the first partition will be sda1, the second sda2, and so on. Create file systems for the partitions:
the labels may differ, check them using `lsblk`

- `mkfs.fat -F32 /dev/sda1` (your EFI partition)
- `mkfs.ext4 /dev/sda2`

### Mount the partitions:
- `mount /dev/sda2 /mnt` - mount as root partition
- `mkdir /mnt/boot` - create a partition for the boot loader
- `mount /dev/sda1 /mnt/boot` - mount to the boot partition

Next, the easiest way to install is to enter archinstall, select pre-mounted in the partitions section, and enter /mnt. The rest is simple and intuitive.