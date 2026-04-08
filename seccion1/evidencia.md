1. What is LUKS and what is its relationship to dm-crypt in the Linux kernel?
 Explain the
role of the device mapper in the encryption process.
LUKS (Linux Unified Key Setup) is the disk encryption standard for Linux that
 adds a header
to partitions to manage keys and algorithms (Fruhwirth, 2021). dm-crypt is
 the kernel
subsystem that performs transparent encryption/decryption of data. The Device
 Mapper
acts as the framework that allows projecting a physical block device
 (encrypted) onto a
user-accessible virtual device (decrypted).

2. What is the difference between full disk encryption (FDE) and
 filesystem-level
encryption (FDI)? Mention two advantages and two limitations of each.

Full Disk Encryption (FDE) encrypts the entire storage device, including free
 space and
metadata, whereas Filesystem-Level Encryption encrypts individual files or
 directories
Type Advantages Limitations

FDE

Protects metadata and
temporary files; requires no
file-by-file management.

High impact if the header is
lost; does not allow granular
access control per user.

Filesystem

Allows backups of encrypted
files; different users can have
distinct keys.

Exposes metadata (filenames,
sizes); does not encrypt the
disk&#39;s free space.

3. What is LVM and what are its three layers of abstraction (PV, VG, LV)? What
advantages does LVM offer over traditional partitioning in a server environment?
LVM (Logical Volume Manager) is a volume manager that provides an abstraction
 layer over
physical storage
PV (Physical Volume): Raw physical disks or partitions.
VG (Volume Group): A grouping of one or more PVs into a storage pool.
LV (Logical Volume): A &quot;virtual partition&quot; created from the VG,
 where the file system resides.
Advantage on servers: It allows for hot resizing of volumes and combining
 multiple physical
disks into a single logical unit without restarting.

4. Explain what happens during the boot process of a system with LUKS+LVM: at
 what point is
the decryption password requested and what role does GRUB play in this process?
During boot, GRUB loads the kernel and the initramfs. The decryption password
 is requested
during the initial userspace stage (initramfs), before mounting the root
 directory (/) (Shotts,
2019). GRUB&#39;s role is to locate the boot partition (usually unencrypted)
 and pass the necessary
parameters to the kernel so that dm-crypt can open the LUKS container; once
 open, LVM
detects the logical volumes and allows the system to continue booting
Dobra, C. (2024, mayo 21). Encryption with LUKS. Ticrypt.com.
https://ticrypt.com/blog/LuksEncryption/

Ahmed, F. (2025, septiembre 23). Why I Encrypt Linux Disks with LUKS (Even
on servers in the Data Center). Medium.
https://medium.com/@bornaly/why-i-encrypt-linux-disks-with-luks-
even-on-servers-in-the-data-center-515448f3173b

The Linux command line for beginners. (s/f). Ubuntu. Recuperado el 8 de abril
de 2026, de https://ubuntu.com/tutorials/command-line-for-beginners
