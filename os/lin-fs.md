---
title: LINUX - Souborové systémy, disky, LVM, ...
---

## Soubory

`stat soubor` ... informace o souboru - čas modifikace, přístupu atd.  

### Přístup k souborům procesů

`fuser /mnt/a` ... seznam procesů, které využívají /mnt/a  
`fuser -vk /mnt/a` ... vypíše všechny procesy, které přistupovaly k /mnt/a, a ukončí je  
`lsof` ... výpis otevřených souborů  
`ls -l /proc/*/fd/*` ... další způsob, jak vylistovat otevřené soubory  

### Práva k souborům

`chown -R root:root /etc` ... změní vlastníka adresáře a souborů rekurzivně  
`chgrp root /etc/hosts` ... změní skupinu vlastníka souboru  
`chmod 755 aaa.txt` ... změní přístupová práva k souboru  
`tune2fs -o acl /dev/sda3` ... zapne funkci ACL na FS  
`mount -o acl /dev/sda3 /mnt/a` ... připojení s funkcí ACL  
`getfacl` ... ukáže ACL (Access Control List) přístupy  
`setfacl -m u:visitor:rx /home/schedule.txt` ... nastaví ACL na soubor /home/schedule.txt tak, že uživatel visitor má přístup rx  
`setfacl -x g:visitors /home/schedule.txt` ... zruší ACL na soubor /home/schedule.txt pro skupinu visitors  
`setfacl -m d:u:student:rw /home` ... nastaví výchozí ACL pro adresář /home pro studenta na rw  
`setfacl --remove-default /home` ... zruší výchozí práva k adresáři home  

## Souborové systémy

[Souborové systémy](http://www.lissot.net/partition/) - [ext2](http://www.freesoftware.fsf.org/ext2-doc/), ext3, ext4, ReiserFS, BtrFS  

`/etc/fstab` ... seznam nadefinovaných FS  
`/etc/mtab` ... seznam aktuálně připojených FS  
`/etc/crypttab` ... seznam FS k rozšifrování během startu  
`badblocks /dev/fd0 1440` ... kontrola povrchu diskety  
`badblocks -n /dev/hda8` ... po odpojení /dev/hda8 nedestruktivní kontrola povrchu disku  
`blkid` ... přečte FS a identifikuje je (typ FS, UUID)  
`blobfuse` ... připojení zařízení BLOB (například [Azure Blob Storage](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-how-to-mount-container-linux))  
`cat /proc/filesystems` ... filesystémy, které jsou k dispozici  
`cat /proc/partitions` ... seznam zařízení, která jsou k dispozici  
`cfdisk /dev/sda` ... uživatelsky přívětivější fdisk  
`cryptsetup luksOpen /dev/mapper/VG-LV FSname` ... odemkne zašifrovaný FS /dev/VG/LV a vytvoří z něj odemčené zařízení /dev/mapper/FSname  
`cryptsetup luksClose FSname` ... zamkne zašifrovaný FS (`lsblk` - vylistuje)  
`cryptsetup -y create luks-data /dev/vgTL/lv.data` ... vytvoří šifrování na LV  
`cryptsetup -v -c "aes-cbc-essiv:sha256" -q --verify-passphrase luksFormat /dev/mydev/zipdisk` ... vytvoří a zformátuje zařízení do správného formátu LUKS a označí zařízení  
`cryptsetup resize sdb1_crypt -v` ... změna velikosti  
`cryptsetup luksDump /dev/mapper/VG-LV` ... informace o zašifrovaném FS  
`dd if=/dev/zero of=/dev/fd0 obs=512 count=200k` ... nízkoúrovňové formátování  
`dd if=/dev/hda of=/dev/null` ... test sektorů  
`dd if=/dev/zero of=aa count=2000000` ... test rychlosti zápisu  
`dmsetup ls` ... seznam disků namapovaných pomocí device mapperu (/dev/mapper)  
`dmsetup info` ... informace o jednotlivých discích namapovaných pomocí device mapperu (v /dev/mapper)  
`dmsetup table` ... tabulka zařízení mapperu  
`debugfs /dev/hda2` ... obnovení smazaných souborů  
`dumpe2fs /dev/sda6` ... podrobné informace o FS  
`e2fsadm -L+2G /dev/Volume00/mylv` ... rozšíří LV + FS o 2G (musí být odpojený FS)  
`e2fsck -c /dev/hda8` ... označení vadných sektorů  
`e2label /dev/hda1 root_disk` ... změní LABEL pro /dev/hda1 na root_disk  
`e2label /dev/hda1` ... ukáže label zařízení /dev/hda1  
`edquota` ... změní vzorového uživatele pro quota a aplikuje pravidla na jiné uživatele  
`edquota -t` ... změní dobu, kdy se ze soft kvóty stane hard kvóta  
[`encfs`](https://www.root.cz/clanky/encfs-sifrovani-souboru-jinak-a-bez-problemu/) ... připojení zašifrovaného adresáře, odpojení pomocí `fusermount -u`  
`extundelete --restore-all /dev/hda1` ... obnoví ([undelete](http://extundelete.sourceforge.net/index.html)) všechny soubory z /dev/hda1 na ext4/ext3 do ./RECOVERED_FILES  
`fdisk /dev/hda` ... vytváření/měnění/rušení FS na /dev/hda  
`fdisk -l /dev/sda` ... seznam oddílů na /dev/sda  
`fdisk -s /dev/sda1` ... počet bloků na oddílu /dev/sda1  
`fdformat /dev/fd0H1440` ... (floppy disk format) formátování disket  
`findfs LABEL=label` ... rozpozná, jaký FS má jmenovku label  
`fsck -t ext2 /dev/hda2` ... kontrola a oprava FS  
`losetup /dev/loop0 /path/to/container1` ... vytvoří loop zařízení /dev/loop0 ze souboru /path/to/container1  
`losetup -d /dev/loop0` ... zruší zařízení /dev/loop0  
`lsscsi` ... zobrazí SCSI disky  
`ls /dev/disk/*` ... výpis FS, jejich UUID a dalších údajů  
`lsblk --fs` ... vylistuje bloková zařízení a jejich FS (včetně šifrovaných LUKS)  
`mkbootdisk --device /dev/fd0 2.4.2-3` ... vytvoření bootovací diskety  
`mkdosfs -cv -F 32 /dev/fd0` ... vytvoří DOS Filesystem na disketě  
`mke2fs` ... vytvoří ext2/ext3 FS  
`mkfs -c -t ext2 /dev/fd0` ... vytvoření FS EXT2 na disketě  
`mkfs.ext2 fs1` ... zformátuje fs1 na ext2  
`mkfs.ext2 -c -c /dev/hdc1` ... naformátuje hdc1, použije několikanásobný zápis - test zápisu  
`mount -t usbfs usbfs /proc/bus/usb` ... ukáže, jaké USB porty jsou na počítači a také ve kterém jsou USB zařízení  
`mount -t iso9660 -o loop image.iso /mnt/isoimage` ... připojí ISO do adresáře  
`mount -o noatime,nodiratime /dev/hda1 /mount` ... připojení bez záznamu access time  
`mount -o remount,rw,acl,usrquota,grpquota /mnt/a` ... znovu připojí FS /mnt/a s parametry read-write, acl a quota  
`mount -t ext3 /dev/sda1 /mnt/crypto/ -o encryption=aes-256` ... připojení zašifrovaného FS  
`mount -t` [`ecryptfs`](https://www.howtoforge.com/tutorial/how-to-encrypt-directories-with-ecryptfs-on-ubuntu-16-04/) `/home/secure /home/secure` ... připojení zašifrovaného adresáře pomocí eCryptFS  
`mount fs1 ~/a -o loop` ... připojí soubor jako disk  
`mount LABEL=data-disk /mnt/data` ... připojí disk s popiskem data-disk  
`parted /dev/hda` ... program na práci s ext2/FAT/FAT32 (zmenšování, zvětšování, přesouvání, ...)  
`partprobe` ... informuje OS o změně FS  
[`photorec`](http://www.cgsecurity.org/wiki/PhotoRec_Step_By_Step) ... undelete pro FAT, EXT2/3/4 atd. - obnovení smazaných souborů  
`quotacheck -cugm /` ... vytvoří soubor user a group quota pro FS /  
`quotaon -g /` ... zapne skupinové kvóty pro FS /  
`quotaoff -a` ... vypne kvóty pro všechny FS  
`quota -g users` ... ukáže využití disku a kvótu pro skupinu users  
`repquota -u -a` ... shromáždí kvóty pro všechny filesystémy a uživatele  
`repquota -a` ... ukáže všechny kvóty  
`resize2fs -p /dev/vg0/data` ... rozšíří FS /dev/vg0/data na maximum, napíše využití disku (FS může být připojený)  
`setquota -g users 20000 100000 100 200 /` ... mění nastavení kvót pro konkrétního uživatele nebo skupinu  
`sfdisk -l -x` ... (jako root) seznam všech FS, které jsou k dispozici  
`sfdisk -d /dev/sda > /zaloha_sda` ... zazálohuje informace o FS  
`sfdisk /dev/sda < /zaloha_sda` ... obnovení oddílu ze zálohy  
`tune2fs -j /dev/hda2` ... nastavování parametrů FS. Přidá žurnál (ext2 -> ext3)  
`tune2fs -l /dev/sda7` ... ukáže nastavení FS  
`warnquota` ... varuje uživatele před překročením kvóty  

## Šifrované FS

[Truecrypt](http://www.truecrypt.org) + [popis](https://help.ubuntu.com/community/TruecryptHiddenVolume)  
`truecrypt data.ts` ... namapuje data.ts na /dev/mapper/truecrypt1, textový režim  
`truecrypt --mount --fs-options=rw,nosuid,nodev,umask=077,uid=501,gid=501 -k data.tc.key -p HESLO /mnt/data.ts /mnt/aaa` ... připojí FS  
`truecrypt -d /mnt/aaa` ... odpojí FS  
`realcrypt -t -d` ... odpojí všechna zařízení TC  
`realcrypt -t -c` ... vytvoření nového zašifrovaného kontejneru v textovém režimu  
`realcrypt -t -l` ... vylistuje všechna připojená zařízení TrueCrypt  
`realcrypt -t --mount --filesystem=none data.tc` ... rozšifruje a namapuje souborový kontejner data.tc na zařízení /dev/truecryptX  
`cryptsetup` ... LUKS šifrování disku  
[Šifrování disku a instalace Ubuntu](https://medium.com/@chrishantha/encrypting-disks-on-ubuntu-19-04-b50bfc65182a)  

## Boot sektor, bootování

`mkinitrd /boot/initrd` ... vytvoří initrd RamDisk s moduly  
**GRUB**  
`grub-install --root-directory=/mnt /dev/sda` ... nahraje grub do bootovacího sektoru disku  
`dd if=stage1 of=/dev/fd0 bs=512 count=1; dd if=stage2 of=/dev/fd0 bs=512 seek=1` ... manuální nahrání grubu do boot sektoru  
**GRUB2**  
`/boot/grub/grub.cfg` ... konfigurace, neupravuje se přímo  
`/etc/default/grub` ... editují se globální parametry grubu. Změny se musí aplikovat příkazem `/usr/sbin/update-grub`  
`/etc/grub.d/*` ... posloupnost akcí prováděných programem grub-mkconfig. Ten tuto posloupnost převádí do /boot/grub/grub.cfg  
`/usr/sbin/grub-install` ... doporučená cesta, jak zavést grub2 na zařízení  
`/usr/sbin/update-grub` ... doporučená cesta, jak aktualizovat konfiguraci grubu2, např. po změnách parametrů v /etc/default/grub. Spouští grub-mkconfig  
`/usr/sbin/grub-mkconfig` ... provádí převod definic v /etc/grub.d/* do grub.cfg  

## Swap disk

`mkswap -L SWAP-hda6 /dev/hda6` ... naformátuje FS /dev/hda6 jako swap FS s popiskem  
`mkswap /tmp/swap` ... naformátuje soubor pro swap FS  
`swapon -a` ... použije všechny nadefinované disky v /etc/fstab pro swapování  
`swapon -s` ... ukáže stav všech swapovacích zařízení  
`swapon /tmp/swap` ... zapne swapování i do souboru /tmp/swap  
`swapoff -a` ... zruší swapování na všech zařízeních  

## LVM

[`dmsetup`](http://linux.die.net/man/8/dmsetup) ... nízkoúrovňový příkaz pro práci s LV  
`vgchange -an designvg` ... deaktivuje VG  
`vgchange -ay designvg` ... aktivuje VG  
`dmsetup info /dev/VG/LV1` ... informace o LV LV1  
`e2fsadm -L+2G /dev/Volume00/mylv` ... rozšíří LV + FS o 2G (musí být odpojený FS)  
`importvg designvg` ... importuje designvg  
`lvcreate -L 4G -n mylv Volume00` ... vytvoří LV ve VG o velikosti 4G  
`lvcreate --size 200M -s -n mysnap /dev/Volume00/mylv` ... vytvoří snapshot LV mylv, 200 MB pro změny  
`lvdisplay` ... informace o LV  
`lvextend -L +50M /dev/vg0/data` ... rozšíří LV data o 50 MB  
`lvreduce -L -20M /dev/vg0/data` ... zmenší LV o 20 MB  
`lvremove /dev/Volume00/mysnap` ... zruší LV  
`lvs -o +devices` ... seznam LV a zařízení, na kterých jsou  
`pvmove /dev/hda1` ... přesune všechny bloky (PE=PP) z /dev/hda1, aby byl prázdný  
`pvcreate /dev/sda1` ... vytvoří PV  
`pvdisplay` ... ukáže všechny PV  
`pvs -o +lv_name` ... seznam PV i s LV, která na nich jsou  
`pvscan` ... hledá na oddílech PV všechna LV (např. exportované VG)  
`vgcfgbackup aaavg` ... zálohování VGDA skupiny volume aaavg  
`vgcfgrestore` ... obnoví VGDA ze zálohy  
`` for i in `vgcfgrestore -f oraclevg.conf.OK -ll|grep "PV UUID"|awk '{ print $3 }'`; do A=`vgcfgrestore -f oraclevg.conf -ll | grep -B11 $i|head -1|awk '{ print $3 }'`; B=`vgcfgrestore -f oraclevg.conf.OK -ll | grep -B11 $i|head -1|awk '{ print $3 }'`; vgcfgrestore -f oraclevg.conf.OK -o $B $A; echo; done ``  
`vgcreate vg0 /dev/sda1` ... vytvoří VG vg0 z PV /dev/sda1  
`vgdisplay` ... informace o VG  
`vgexport designVG` ... exportuje neaktivní VG  
`vgextend Volume00 /dev/sda1` ... přidá PV do VG  
`vgreduce vg0 /dev/hda1` ... odebere /dev/hda1 z VG vg0  
`vgs` ... seznam VG  

## Softwarový RAID

`cat /proc/mdstat` ... ukáže konfiguraci softwarového RAID  
`mdadm` ... práce s poli RAID  
`mdadm -C /dev/md0 -l 1 -n 2 /dev/sda5 /dev/sda8` ... vytvoří nové programové pole RAID1 ze 2 disků  
`mdadm -D /dev/md0` ... vypíše informace o poli RAID /dev/md0  
`mdadm /dev/md0 -f /dev/sdm2` ... označení disku /dev/sdm2 jako vadného  
`mdadm /dev/md0 -r /dev/sdm2` ... odebrání disku /dev/sdm2 z pole  
`mdadm /dev/md0 -a /dev/sdm2` ... přidání disku /dev/sdm2 do pole  
`mdadm -A --scan` ... projde všechna zařízení a sestaví z nich pole RAID, které bylo dříve vytvořeno  
`cat /proc/mdstat` ... pole RAID  

## Multipathing

[Device Mapper Multipathing](http://www.redhat.com/docs/manuals/csgfs/browse/4.6/DM_Multipath/index.html)  

`device-mapper-multipath` ... balíček  
`dm-multipath` ... modul jádra podporující failover atd.  
`multipath` ... příkaz - vypisuje a konfiguruje zařízení, spouští se běžně v /etc/rc.sysinit, udevem nebo initramfs  
`multipathd` ... démon, monitoruje cesty  
`kpartx` ... příkaz, vytváří zařízení DM (/proc) potřebná pro souborové systémy (FS)  
`/etc/multipath.conf` ... konfigurace  
`dmsetup ls` ... seznam zařízení multipath  

`echo "scsi-qlascan" > /proc/scsi/qla2200/1` ... znovu prohledá zařízení na FC  
`echo "scsi add-single-device 3 0 0 0" > /proc/scsi/scsi` ... přidá zařízení (/dev) podle toho, co našel qlascan  
`echo "scsi remove-single-device 3 0 1 0" > /proc/scsi/scsi` ... odebere zařízení (/dev)  

### SDD driver

`cfgvpath` ... znovu prohledá zařízení pro SDD  
`service sdd start/stop/status/restart` ... služba SDD  
`datapath query device` ... seznam disků spravovaných SDD  
`scli`, `sclient` ... nástroj na konfiguraci karty FC - Fibre Channel  

## Hardware

### INFO - disky

`/proc/ide/ide0/hda/model` ... název modelu disku  
`/proc/ide/ide0/hda/capacity` ... počet 512bajtových bloků  
`smartctl -l error /dev/hda` ... S.M.A.R.T. záznamy o chybách  
`smartctl -a /dev/hda` ... všechny informace S.M.A.R.T. (smartmontools.sourceforge.net)  
`hdparm /dev/hda` ... zjistí možnosti disku (dma atd.)  
`hdparm -c1 -d1 /dev/hda` ... zapne dma a IO_support32  
`hddtemp /dev/hdd` ... (www.guzu.net/linux/hddtemp.php) monitorování teploty disku -s log  
`hddtemp -d /dev/hda; telnet localhost 7634` ... démon, přes TCP ukazuje teplotu  
[`sg_scan`](http://www.digipedia.pl/man/doc/view/sg_scan.8/) ... součást balíčku sg3_utils, skenuje SCSI disky /dev/sgX nebo /dev/sdXX  

### TEST - disky

`dd if=/dev/hda of=/dev/null` ... test sektorů  
`mkfs.ext2 -c -c /dev/hdc1` ... naformátuje hdc1, použije několikanásobný zápis - test zápisu  
`dd if=/dev/zero of=aa count=2000000` ... test rychlosti zápisu  
`debugfs /dev/hda2` ... obnovení smazaných souborů  

`lsdev`  
`procinfo`  

`/proc/sys/dev/cdrom/autoeject`, `autoclose`, `lock` ... vlastnosti mechaniky CD-ROM: automatické vysunutí po odpojení, automatické zasunutí při připojování, zámek při připojování  

## INFO - disky

`/proc/ide/ide0/hda/model` ... název modelu disku  
`/proc/ide/ide0/hda/capacity` ... počet 512bajtových bloků  
`smartctl -l error /dev/hda` ... S.M.A.R.T. záznamy o chybách  
`smartctl -a /dev/hda` ... všechny informace S.M.A.R.T. (smartmontools.sourceforge.net)  
`hdparm /dev/hda` ... zjistí možnosti disku (dma atd.)  
`hdparm -c1 -d1 /dev/hda` ... zapne dma a IO_support32  
`hddtemp /dev/hdd` ... (www.guzu.net/linux/hddtemp.php) monitorování teploty disku -s log  
`hddtemp -d /dev/hda; telnet localhost 7634` ... démon, přes TCP ukazuje teplotu  

Storage - manipulace s disky  
`echo "scsi-qlascan" > /proc/scsi/qla2200/1` ... skenování disků ze Storage  
`echo "scsi remove-single-device 3 0 1 0" > /proc/scsi/scsi` ... odebrání disku ze Storage v /dev  
`echo "scsi add-single-device 3 0 0 0" > /proc/scsi/scsi` ... přidání disku ze Storage do /dev  

## Vypalování CD

`mkisofs -J -r -o output.iso dir_with_files/` ... z adresáře vytvoří ISO  
`mkisofs -J -r -C 0,145024 -M ATAPI:0,1,0 -o output1.iso dir_with_files/`  
`mkisofs -J -r -C $(cdrecord dev=ATAPI:0,1,0 -msinfo) -M ATAPI:0,1,0 -o output1.iso dir_with_files/`  
`cdrecord dev=ATAPI:0,1,0 -msinfo` ... zjistí, kde se má začít další session u multisession  
`cdrecord -scanbus` ... vypíše CD a DVD zařízení  
`cdrecord dev=0,0,0 blank=fast` ... vymaže přepisovatelné CD  
`cdrecord dev=ATAPI:0,1,0 -v -multi -pad -data output.iso`  
`cdrecord -v dev=0,0,0 -pad -audio *.wav` ... vypálí audio stopy  
`mkisofs -J -r dir_with_files/ | cdrecord dev=ATAPI:0,1,0 -v -multi -pad -data -`  
`mkisofs -r -o (image file) (source directory); mount -t iso9660 -o ro,loop=/dev/loop0 (image file) /mnt/cdrom` ... připojí ISO  
`growisofs` ... kombinace mkisofs a cdrecord  
Paketový zápis na CD (linux+06/3) (packet-cd.sourceforge.net/) (sourceforge.net/projects/linux-udf)  

## SAN Event (Storage Area Network)

date  
/var/log/messages  
dmesg  
uname -a  
sysreport (Red Hat)  
datapath query adapter  
datapath query device  

## Zálohy/obnovení souborů

[MONDo](http://www.mondorescue.org/) ... bootovatelné zálohy Linuxu  
`SystemImager` ... instalace, zálohy Linuxu  

## Příklady

### Rozšíření FS v LVM s ext2/3

```bash
umount /adr
e2fsadm -L+1G /dev/myvg/homevol
mount /adr
```

nebo

```bash
umount /adr
lvextend -L+1G /dev/myvg/homevol
resize2fs /dev/myvg/homevol
mount /adr
```

### Rozšíření FS v LVM s ReiserFS

`mount /adr`  
`resize_reiserfs -f /dev/myvg/homevol`  

### Rozšíření FS v LVM s XFS

`mount /adr`  
`xfs_growfs /home`  

### Vytvoření virtuálního FS ze souboru

`dd if=/dev/zero of=fs1 obs=512 count=200k` ... vytvoří prázdný soubor o velikosti 100 MB  
`mkfs.ext2 fs1`  
`mount fs1 ~/a -o loop`  

### Záloha disku

```bash
dd if=/dev/hda of=/tmp/aaa (nebo cat /dev/hda > /tmp/aaa)
mount -o loop /tmp/aaa
cat /tmp/aaa > /dev/hda1
dd if=/dev/zero of=filler_file; sync; rm filler_file   # zaplní zbývající místo na disku nulami
```

### Vypalování CD

```bash
cdrecord -scanbus
mkisofs -J -r -o output.iso dir_with_files/
cdrecord dev=ATAPI:0,1,0 -msinfo   # zjistí, kde se má začít další session u multisession
```

nebo

```bash
mkisofs -J -r dir_with_files/ | cdrecord dev=ATAPI:0,1,0 -v -multi -pad -data -
```

### Vytvoření RAM-disku - disk z paměti RAM

`mknod -m 660 /dev/ram b 1 1`  
`chown root.disk /dev/ram`  
`dd if=/dev/zero of=/dev/ram bs=1k count=4k` ... vyčistí paměť o velikosti 4 MB  
`/sbin/mkfs -t ext2 -m 0 /dev/ram 4096` ... vytvoří strukturu ext2 na 4 MB RAM  
`mount -t ext2 /dev/ram /mnt/disk` ... připojí paměťový RAM disk  

### Odkazy

[http://www.g-loaded.eu/2005/11/10/encrypt-devices-using-dm-crypt-and-luks/](http://www.g-loaded.eu/2005/11/10/encrypt-devices-using-dm-crypt-and-luks/) moc pěkné návody na různé věci
