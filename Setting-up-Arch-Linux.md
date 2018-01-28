
## Setup Arch Linux with UEFI, LVM and LUKS  <a name="setting-up-arch"></a>
A secure Arch linux setup with UEFI, encrypted LVM LUKS and hardened system. Download the current version of Arch Linux which can be downloaded at archlinux.org/download. If Arch is being setup on a virtual machine make sure to change settings to UEFI.

## Table of Contents
- [Setup Arch Linux with UEFI, LVM and LUKS  <a name="setting-up-arch"></a>](#setup-arch-linux-with-uefi--lvm-and-luks---a-name--setting-up-arch----a-)
  * [Requiements](#requiements)
  * [Initial setup](#initial-setup)
    + [Check UEFI is active](#check-uefi-is-active)
    + [Check network connectivity](#check-network-connectivity)
    + [Setup mirrors](#setup-mirrors)
  * [Setup the partitions](#setup-the-partitions)
    + [Encrypt the partition (LUKS)](#encrypt-the-partition--luks-)
    + [LVM setup](#lvm-setup)
    + [Mount and format partitions](#mount-and-format-partitions)
  * [Setup base system](#setup-base-system)
    + [Generate fstab](#generate-fstab)
    + [Chroot into the system](#chroot-into-the-system)
    + [Setup configuration files](#setup-configuration-files)
    + [Basic user configuration](#basic-user-configuration)
  * [Boot loader](#boot-loader)
  * [Finalise the Arch installation](#finalise-the-arch-installation)

### Requiements
* An internet connection throughout the installation
* UEFI is required
* Arch Linux ISO
* Previous Linux experience
***


### Initial setup

#### Check UEFI is active
Check if your system is running UEFI by entering the following:
<pre><code># ls /sys/firmware/efi</code></pre>

#### Check network connectivity
Setup wifi or ethernet so the packages can be downloaded from the mirrors later on.

Check the connectivity by pinging Google:
<pre><code># ping -c 3 8.8.8.8</pre></code>

#### Setup mirrors
Get [mirrorlists](https://www.archlinux.org/mirrorlist/) from your location and add them to configuration file.
<pre><code># vim /etc/pacman.d/mirrorlist</pre></code>

***

### Setup the partitions
Check partitions and disk space. The amount of GB each logical volume will depend on your disk space.
<pre><code>lsblk</pre></code>

[Gdisk](https://www.rodsbooks.com/gdisk/gdisk.html) can be used to create new partitions. 2 partitions will be created in this example. The first one is for the UEFI boot and the second one is for the LVM. Enter the following command to begin configuring the partitions:
<pre><code># gdisk /dev/sda</pre></code>
**WARNING** This next command will overwrite all partiitons. Confirm the overwrite when prompted.
<pre><code>o</pre></code>
Creating the first partiton will be EFI, 512MB is efficent enough for a boot partiton.
<pre><code>n
Partion number (choose default usally, press enter)
First sector (press enter)
Last sector (+512MB)
Hex code (ef00)
</pre></code>
Entering the ef00 will chane it to a **EFI system** partiton. The second partition will be the Linux LVM which will be encrypted and will contain the file system.
<pre><code>n
Partition number (choose default)
First sector (press enter)
Last sector (press enter, this will use the remaining space on the disk for the partition) 
Hex code (8e00)
</pre></code>
Save the partiton changes:
<pre><code>
w
</pre></code>

#### Encrypt the partition (LUKS)
To encrypt  our entire system we will be using LUKS. This will encrypt the LVM /dev/sda2 with LUKS. A passphase for the partition is required.
<pre><code># cryptsetup luksFormat /dev/sda2</pre></code>

The 'lvm' is the name of the LVM. For simplicity i named it 'lvm'.
<pre><code># cryptsetup open —type luks /dev/sda2 lvm</pre></code>

#### LVM setup
Setup physical volume:
<pre><code># pvcreate /dev/mapper/lvm</pre></code>

Setup volume and volume name
<pre><code># vgcreate volume /dev/mapper/lvm</pre></code>

Logical volume setup. The swap lvcreate is optional depending on if you need / want swap space. The swap space does not require a large amount of space, 4GB is used.  
<pre><code># lvcreate -L4G volume -n swap</pre></code>

The root size will depend on how big your disk space is, in my example i am going with 20G.
<pre><code># lvcreate -L20G volume -n root</pre></code>

The home lvcreate will allocate any other space available to home. 
<pre><code># lvcreate -l FREE100% volume -n home</pre></code>

#### Mount and format partitions   
Format the partitions with ex54 and swap if used in previous steps.

<pre><code>mount /dev/mapper/volume-root /mnt
mkdir /mnt/home
mkdir /mnt/boot
mount /dev/mapper/volume-home /mnt/home
mount /dev/sda1 /mnt/boot
swapon /dev/mapper/volume-swap
</pre></code>

***

### Setup base system
Now that we have setup the partiitons, LVM and mounted them. We can begin installing the base system and setup configuration files. Start by installing base and base-devl. In addition to installing the base system we are installing some wifi tools, Vim and sudo.
<pre><code># pacstrap /mnt base base-devel wireless_tools dialog wpa_supplicant wpa_actiond vim sudo</pre></code>

#### Generate fstab
Fstab is the file system table used to decide how each partition is used. To generate fstab we type the following line:
<pre><code># genfstab -p /mnt >> /mnt/etc/fstab</pre></code>

#### Chroot into the system
<pre><code># arch-chroot /mnt</pre></code>

#### Setup configuration files
Edit the locale.gen file and uncomment your country
<pre><code>vim /etc/locale.gen</pre></code>

Once your location is uncommented, enter the following commands:
<pre><code>locale-gen
locale > /etc/locale.conf
</pre></code>

Enter hostname:
<pre><code>vim /etc/hostname</pre></code>

Setup the timezone:
<pre><code>ln -s /usr/share/zoneinfo/Europe/London /etc/localtime</pre></code>

Setup the clock:
<pre><code>hwclock —systohc —utc</pre></code>

Enable the 32 bit repositories (optional), this allows you to install extra packages if needed. Allows both 64 and 32bit programs to be installed. To enable this edit the configuration file and uncomment [multilib].
<pre><code>vim /etc/pacman.conf
pacman -Sy
</pre></code>

#### Basic user configuration

Setup a root password:
<pre><code>passwd</pre></code>

Add a user: (NAME is the user)
<pre><code># useradd -m -g users -G wheel, storage,power -s /bin/bash NAME</pre></code>

Setup users password:
<pre><code># passwd NAME</pre></code>

Configure the sudoers file:
<pre><code># vim /etc/sudoers</pre></code>
Uncomment the line to allow the new user to use 'sudo':
<pre><code>%wheel ALL=(ALL) ALL</pre</code>

***

### Boot loader

Access the following config file:
<pre><code>vim /etc/mkinitcpio.conf</pre></code>

Add encrypt and lvm2 to the line below after keyboard. This will allow you to use the keyboard to enter your password before 'encrypt' is run. If this is not entered, the keyboard will not work when entering the password.
<pre><code># base udev autodetect modconf block keyboard encrypt lvm2 filesystem fsck. </pre></code>

<pre><code># mkinitcpio -p linux</pre></code>

Setup the boot loader path:
<pre><code>bootctl —path=/boot/ install</pre></code>

Edit the config file with following lines:
<pre><code>
vim /boot/loader/loader.conf

default arch 
timeout 5
editor 0
</pre></code>

Setup the boot loader UUID:
<pre><code>vim /boot/loader/entries/arch.conf</pre></code>

Get the UUID in Vim:
<pre><code>:read ! blkid /dev/sda2</pre></code>

Enter the following code in this configuration file:
<pre><code>
title Arch Linux
linux /vmlinuz-linux
initrd /initramfs-linux.img
options cryptdevice=UUID=1234-566-67-80:volume root=/dev/mapper/volume-root quiet rw
</pre></code>

### Finalise the Arch installation 
To finish off the installation we need to exit chroot, umount all the partitions, and reboot the machine.
<pre><code>exit
umount -R /mnt
reboot
</pre></code>
Once the machine has been rebooted, a login prompt will appear and the installation is complete. 

If issues ouccur during the installation you can mount the LVM and chroot back into Arch and backtrack to make changes.
