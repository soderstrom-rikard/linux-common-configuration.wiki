Welcome to the linux-common-configuration wiki!

WIP

# Arch Linux Install
1. Create usb installer `dd bs=4M if=archlinux.iso of=/dev/sdX && sync`
1. Boot USB (bios specific key, i.e Enter,F8,F10,F12)
1. Set swedish keyboard in installer `loadkeys sv-latin1`
1. Configure networking (ping google.com to verify)
1. Partition and create filesystem (example `mkfs.ext4 /dev/sdaX`)
1. Mount partitions, i.e. `mount /dev/sdaX /mnt; mkdir /mnt/{boot,home}; mount /dev/sdaY /mnt/boot; mount /dev/sdaZ /mnt/home`
1. Bootstrap Pacman with `pacstrap -i /mnt base base-devel`
1. Create initial file system table, i.e. `genfstab -U -p /mnt >> /mnt/etc/fstab`
1. Change root into installed file system `arch-chroot /mnt /bin/bash`
1. Install video driver package **nvidia/intel/amd**
1. Install xorg `pacman -S xorg-{server,xinit}`
1. Configure X keyboard as `localectl set-x11-keymap se pc105`

## Additional packages

```bash
pacman -S awesome firefox gcc git gvim kcachegrind ttf-dejavu valgrind xterm
```

## Multilib
Also install any needed *lib32-* packages. 

# Clone
Clone current repo into home folder.