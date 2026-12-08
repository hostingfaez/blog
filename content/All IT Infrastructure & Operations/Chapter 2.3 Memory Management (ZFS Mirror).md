
Cara nak tau drive yang mana connected to sd yang keberapa a to z. Ada 2 cara

1. Common 

```bash
lsblk
```

```bash
root@seb:~# lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0 931.5G  0 disk 
├─sda1   8:1    0 931.5G  0 part 
└─sda9   8:9    0     8M  0 part 
sdb      8:16   0 447.1G  0 disk 
├─sdb1   8:17   0   1.9G  0 part /boot
├─sdb2   8:18   0  93.1G  0 part /
├─sdb3   8:19   0   3.7G  0 part [SWAP]
└─sdb4   8:20   0 348.4G  0 part /home
sdc      8:32   0 931.5G  0 disk 
├─sdc1   8:33   0 931.5G  0 part 
└─sdc9   8:41   0     8M  0 part 
sdd      8:48   0   1.8T  0 disk /mnt/Syurga_Media
```

2. Specific (Semua Details)

```bash
sudo fdisk -l
```

```bash
Disk /dev/sdc: 931.51 GiB, 1000204886016 bytes, 1953525168 sectors
Disk model: ST1000DM003-1ER1
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: 8621EC40-F1D9-8F4E-AEA7-66AB00E20C35

Device          Start        End    Sectors   Size Type
/dev/sdc1        2048 1953507327 1953505280 931.5G Solaris /usr & Apple ZFS
/dev/sdc9  1953507328 1953523711      16384     8M Solaris reserved 1


Disk /dev/sdb: 447.13 GiB, 480103981056 bytes, 937703088 sectors
Disk model: KINGSTON SA400S3
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x74ce27be

Device     Boot     Start       End   Sectors   Size Id Type
/dev/sdb1  *         2048   3905535   3903488   1.9G 83 Linux
/dev/sdb2         3905536 199217151 195311616  93.1G 83 Linux
/dev/sdb3       199217152 207030271   7813120   3.7G 82 Linux swap / Solaris
/dev/sdb4       207030272 937701375 730671104 348.4G 83 Linux


Disk /dev/sda: 931.51 GiB, 1000204886016 bytes, 1953525168 sectors
Disk model: WDC WD10EZEX-00M
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: E0B21560-EDBF-BF4A-87E4-49CBBCB7B251

Device          Start        End    Sectors   Size Type
/dev/sda1        2048 1953507327 1953505280 931.5G Solaris /usr & Apple ZFS
/dev/sda9  1953507328 1953523711      16384     8M Solaris reserved 1


Disk /dev/sdd: 1.82 TiB, 2000398934016 bytes, 3907029168 sectors
Disk model: ST2000DM001-1ER1
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
```

Bila dah identified drive yang mana. Sebagai contoh kita nak buat zfs mirror untuk dua drive sda dengan sdc. 

2. Install ZFS package

```bash
sudo apt install zfsutils-linux zfs-dkms -y
```

3. Wipe Drive (kalau ada content dalam drive).

```bash
sudo wipefs -a /dev/sda /dev/sdc 
```

4. Format terpulang nak guna flesystem apa (ext4). 

```bash
mkfs.ext4 /dev/sdc
mkfs.ext4 /dev/sda
```

5. Then kita create zfs pool

```bash
zpool create -f namapool mirror /dev/sda /dev/sdc
```

6. Nak verify status / list

```bash
sudo zpool status
sudo zpool list
```

Output yang sepatutnya keluar (kalau mirror jadi).

```bash
pool: namapool
 state: ONLINE
config:

        NAME        STATE     READ WRITE CKSUM
        kunfayakun  ONLINE       0     0     0
          mirror-0  ONLINE       0     0     0
            sda     ONLINE       0     0     0
            sdc     ONLINE       0     0     0
```

### Periodic Snapshot

Automate pruning zfs snapshot so that the disk won't full quickly. This is the step after you have configured your ZFS pool.

```bash
[SERV] f8un99@seb:~ Ψ zfs list -t snapshot
no datasets available
```

This is normal sebab kita tak configure dia auto snapshot kita punya pool. Test manual dulu untuk tengok boleh ke tidak.

```
[SERV] f8un99@seb:~ Ψ sudo zfs snapshot poolname@test1
```

```bash
[SERV] f8un99@seb:~ Ψ zfs list -t snapshot
NAME               USED  AVAIL  REFER  MOUNTPOINT
kunfayakun@test1     0B      -  7.20G  -
```

1. Install package 

```bash
sudo apt update
sudo apt install zfs-auto-snapshot
```

2. Automation script 

```bash
sudo zfs-auto-snapshot --verbose --label frequent poolname
```

3. List all of the auto snapshot.

```bash
ls -l /etc/cron.*/*zfs-auto-snapshot*
```

4. Configure cron for automation. Lets say you want to automate your snapshot weekly.

```bash
ls -l /etc/cron.*/*zfs-auto-snapshot*
```

```bash
[SERV] f8un99@seb:~ Ψ ls -l /etc/cron.*/*zfs-auto-snapshot*
-rwxr-xr-x 1 root root 173 Oct 11  2018 /etc/cron.daily/zfs-auto-snapshot
-rw-r--r-- 1 root root 184 Oct 11  2018 /etc/cron.d/zfs-auto-snapshot
-rwxr-xr-x 1 root root 174 Oct 11  2018 /etc/cron.hourly/zfs-auto-snapshot
-rwxr-xr-x 1 root root 175 Oct 11  2018 /etc/cron.monthly/zfs-auto-snapshot
-rwxr-xr-x 1 root root 173 Oct 11  2018 /etc/cron.weekly/zfs-auto-snapshot
```

So you can remove other than weekly file.

```bash
sudo rm /etc/cron.hourly/zfs-auto-snapshot
sudo rm /etc/cron.daily/zfs-auto-snapshot
sudo rm /etc/cron.monthly/zfs-auto-snapshot
```

If you want to test manually the automation and see the log.

```
sudo /etc/cron.weekly/zfs-auto-snapshot
```

```bash
[SERV] f8un99@seb:~ Ψ zfs list -t snapshot
NAME                                                USED  AVAIL  REFER  MOUNTPOINT
kunfayakun@test1                                      0B      -  7.20G  -
kunfayakun@zfs-auto-snap_frequent-2026-09-10-0747     0B      -  7.20G  -
kunfayakun@zfs-auto-snap_weekly-2026-09-10-0758       0B      -  7.20G  -
[SERV] f8un99@seb:~ Ψ 
```

### Additional 

Kalau ZFS amik banyak sangat RAM (8 GB -> 4GB )

1. Check Dataset ZFS

```bash
zfs get dedup
```

Jika semua dataset menunjukkan nilai off (tetapan lalai ZFS), had 4 GB (atau 6 GB jika mahu lebih ruang metadata cache bagi storan bersaiz lebih 15–20 TB) boleh digunakan tanpa sebarang masalah.

2. Hadkan to 4GB

```bash
echo 4294967296 | sudo tee /sys/module/zfs/parameters/zfs_arc_max
```

3. Simpan config so that permanent 

```bash
echo "options zfs zfs_arc_max=4294967296" | sudo tee /etc/modprobe.d/zfs.conf sudo update-initramfs -u
```

4. Check (wait for a few seconds)

```bash
awk '/^size / {printf "ZFS ARC: %.2f GiB\n", $3/1024/1024/1024}' /proc/spl/kstat/zfs/arcstats free -h
```