---
title: Disky, LVM, souborové systémy
---

## odkazy

[Solaris Volume Manager Administration Guide](http://docs.sun.com/app/docs/doc/816-4520)

## Fyzické/logické zařízení

`iostat` ... info o I/O zařízeních  
`fmthard` ... mění a vytváří VTOC na jednotlivých discích/slice, pozor na chyby, lepší použít `format`  
`prtvtoc /dev/rdsk/c2t0d0s0|fmthard -s - /dev/rdsk/c2t0d0s0` ... naklonuje oddíly podle jednoho disku do druhého  
`format` ... práce s disky  
`prtvtoc /dev/rdsk/c0d0s0` ... informace o celém disku controller 0 disk 0 z VTOC  
`sysdef` ... info o všech zařízeních, i o discích  

## LVM

`metattach d0 c2t3d0s0` ... přidá oddíl c2t3d0s0 do raid d0  
`metattach d9 -m d1` ... přidá do mirror raid d9 pole d1  
`metaclear d0` ... smaže raid d0  
`metadb` ... ukáže všechny meta replica  
`metadb -a -c 2 -f c2t1d0s6 c2t2d0s6` ... vytvoří 2 data replica na oddílech c2t1d0s6 c2t2d0s6 určených pro data state
(force method)
`metadb -d c2t1d0s6` ... odstraní meta replica data z oddílu c2t1d0s6  
`metadb -i` ... ukáže podrobné informace o všech meta replica data  
`metadetach d9 d0` ... odebere z raid pole d9 pole d0  
`metadevadm -u c2t2d0` ... update device parametrů pro vyměněný disk po devfsadm  
`metainit -f d0 2 1 c2t1d0s0 1 c2t2d0s0` ... inicializace RAID 0. Vloží 2 disky, c2t1d0s0 i c2t2d0s0 nejsou
děleny na žádné díly (-f = force ... namountovaný FS)  
`metainit d3 2 2 c2t1d0s0 2 c2t2d0s0` ... inicializace stripovaného RAID-0  
`metainit d9 -m d10` ... vytvoří single-mirror raid d9 z pole d0  
`metainit d5 -p c0d1s1 10m` ... vytvoří soft-partition  
`metainit hsp001 c0d2s1 c0d3s1` ... vytvoří hotspare pool  
`metahs -a hsp000 c0d4s1` ... přidá c0d4s1 do hsp000  
`metahs -e c0d4s1` ... povolí disk v hot-spare (po výměně)  
`metahs -d hsp000 c0d5s1` ... smaže v hsp000 disk c0d5s1  
`metahs -t -all c0d4s1 c0d5s1` ... vymění ve všech hot-spare disk c0d4s1 za c0d5s1  
`metaparam -h hsp001 h0` ... přiřadí hsp001 poli h0  
`metaparam -h none h1` ... zruší hot-spare pro h1  
`metarecover c0t1d1s1 -d -p` ... obnova soft-partitions na vyměněném disku  
`metareplace -e d0 c2t2d0s0` ... výměna disku v RAID-5 proběhla, iniciuje se oprava dat  
`metareplace d0 c2t2d0s0 c2t1d0s0` ... vymění se disk c2t2d0s0 v RAID 5 d0 za c2t1d0s0  
`metaroot d1` (`/dev/dsk/c0d0s0`) ... přepíše `/etc/vfstab` a `/etc/system` pro root FS  
`metastat` ... statistika o raid  
`metastat d10` ... statistika o raid d10  

## FS

`flarcreate` ... vytvoří bootovatelný obraz FS  
`ff /dev/dsk/c0d0s0` ... seznam souborů a inode  
`fsck -F ufs /dev/rdsk/c2t0d0s0` ... kontrola ufs FS /dev/rdsk/c2t0d0s0
`fssnap -d /export/home` (`unmount /dev/rwsnap/0`) ... zruší snapshot  
`fssnap -l` ... ukáže, co je snapováno  
`fssnap -V ufs -o bs=/tmp /export/home` ... udělá snapshot FS /export/home do adresáře /tmp  
`fstyp /dev/rdsk/s2t0d0s0` ... ukáže FS typ daného zařízení  
`growfs /dev/md/rdsk/d0` ... rozšíření FS /dev/md/rdsk/d0  
`` installboot /usr/platform/`uname -i`/lib/fs/ufs/bootblk /dev/rdsk/c0t1d0s0 `` ... nahrání boot sektoru  
`lockfs` ... mění a ukazuje zámky, synchronizuje buffer se stavem disku  
`mount`/`umount` ... připojení, odpojení FS  
`mkfile 32m /swapfile` ... vytvoří soubor o velikosti 32MB určený k diskovým operacím  
`mkfs -F ufs /dev/rdsk/s2t0d0s0 65536` ... vytvoří ufs FS  
`mkfs -F ufs -m /dev/rdsk/s2t0d0s0` ... ukáže, s jakými parametry byl vytvořen FS na daném slice  
`ncheck` ... seznam i-node a jmen souborů na FS  
`newfs -v /dev/rdsk/s2t0d0s1` ... vytvoří FS ufs na disku s2t0d0s1  
`newfs -v /dev/vx/rdsk/newDG/vol_01` ... vytvoří FS na veritas volume  
`newfs -v /dev//rdsk/newDG/vol_01` ... vytvoří FS na veritas volume  
`quot` ... přepočítá kvóty uživatelů na FS  
`tunefs` ... nastavení FS  
`swap -l` ... seznam swap FS  
`swap -a /swapfile` ... přidá soubor /swapfile jako swapovací zařízení  
`swap -d /swapfile` ... odebere soubor /swapfile ze swapovacích zařízení  
`swap -s` ... statistika swapovacích zařízení  
`/etc/vfstab`, `/etc/mtab`, `/etc/dfs/dfstab`, `/etc/dfs/sharetab`, `/etc/rmtab` ... definice FS  

### ZFS

`zpool create testpool mirror c0t0d0 c0t1d0` ... vytvoří pool testpool se zrcadlovými disky  
`zpool create pool2 /home/ocean/disk1` ... vytvoří pool2, datový soubor bude soubor  
`zpool list` ... seznam poolů  
`zpool destroy pool2` ... zruší pool2  
`zpool status pool2` ... stav a informace o pool2  
`zpool attach trout /home/ocean/disk2` ... přidá další datový disk ve formě souboru  
`zpool detach trout /home/ocean/disk1` ... odebere jeden datadisk  
`zpool add trout mirror /home/ocean/disk3 /home/ocean/disk4` ... přidá zrcadlené datadisky  
`zpool iostat -v trout` ... výkonnostní statistika  

`zfs create testpool/test1` ... vytvoří ZFS a namountuje  
`zfs set mountpoint=/var/logs techrx/logs` ... změní mountpoint  
`zfs list` ... seznam ZFS  
`zfs destroy testpool/fs1` ... zruší ZFS  
`zfs unmount testpool/kent` ... odmountuje ZFS  
`zfs mount testpool/kent` ... namountuje ZFS  
`zfs get all testpool/kent` ... získá parametry ZFS  
`zfs set quota=10G testpool/dennisr` ... nastaví kvótu na ZFS  
`zfs get -rHp -oname,property,value quota testpool` ... získá parametry name,property,value  
`zfs set reservation=1G salmon/jeffb` ... nastaví vyhrazené místo pro ZFS  

#### snap

coreadm  

## Zálohování, obnovování záloh

`ufsdump 0uf /dev/rmt/2cn /var` ... zálohování adresáře/FS /var na pásku  
`ufsrestore tf /dev/rmt/2cn` ... vylistování souborů v záloze z pásky  
`ufsrestore xf /dev/rmt/2cn var/a.txt` ... obnovení souboru var/a.txt v záloze z pásky  
`ufsrestore` ... obnovování ze zálohy  
[Zálohování pomocí Veritas NetBackup](/veritas/backup.html)  

### OpenBoot

`banner` ... info o OpenBoot, S/N, atd.  
`boot disk` ... boot z aliasu disk
`devalias` ... seznam aliasů pro zařízení  
`nvalias nextdisk /pci@1d,4/scsi..` ... přiřazení aliasu nextdisk pro zařízení /pci@1d,4/scsi..  
`printenv` ... vypíše proměnné  
`setenv` ... nastavuje proměnné  
`show-devs` ... seznam zařízení  

==SAN event (Storage Area Network)==

```bash
/var/adm/messages
sd.conf
iostat -El
/kernel/drv/*.conf, *=QLogic or JNI
datapath query adapter
datapath query device
ls -lL /dev/rdsk/*
ls -la /dev/vx/dmp/*
format
```

Danail Staykov Kolev
