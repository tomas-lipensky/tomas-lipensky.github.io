---
title: HP-UX - File Systémy, LVM, zálohování, Storage
---

## Soubory

`chacl` ... (change access list) mění ACL k souborům  
`fuser -u /data/data` ... ukáže procesy používající soubor `/data/data`  
`fuser -cu /data` ... procesy, které přistupují na FS `/data`  
`fuser -ku /dev/vg01/datavol` ... zabije procesy, které přistupují na LV `datavol`  
`lsacl` ... ukáže ACL souboru  

## FS - souborové systémy

`/etc/fstab` ... FS, které se mountují při startu OS  
`bdf` ... ukáže volné místo na FS  
`convertfs` ... konverze FS, aby podporoval dlouhé názvy  
`dcopy` ... kopírování FS  
`edquota` ... edituje kvóty  
`extendfs -F vxfs /dev/vg01/rdatavol` ... (extend file system) zvětší odmountovaný VxFS na LV `rdatavol` na maximální velikost LV  
`fsadm` ... (file system administrate) mění namountovaný FS (musí být nainstalovaný balíček)  
`fsadm -F vxfs -E /data` ... ukáže statistiku fragmentace extentů (fragmentů) souborů na FS  
`fsadm -F vxfs -D /data` ... ukáže statistiku fragmentace adresářů  
`fsadm -F vxfs -de -t 600` ... defragmentuje soubory i adresáře po dobu max. 600 sekund  
`fsadm -F vxfs -b 32m /dev/vg01/rdatavol` ... online mění velikost FS na LV `rdatavol` (musí být licence OnlineJFS)  
`fsadm -F vxfs /data` ... ukáže, zda FS `/data` podporuje soubory delší než 2 GB  
`fsadm -F vxfs -o largefiles /data` ... zapne podporu velkých souborů  
`fsck -F vxfs /dev/vg01/rdatavol` ... (file system check) oprava poškozeného, nekonzistentního FS (zkontroluje podle žurnálu)  
`fsck -F vxfs -o full,nolog /dev/vg01/rdatavol` ... otestování a oprava celého VxFS, ne podle žurnálu  
`fsdb` ... (file system debugger) prohlížení žurnálu FS a opravování FS  
`fstyp -v /dev/vg00/rlvol1` ... zjistí typ FS na LV `lvol1`, `-v` parametry FS  
`quotacheck` ... otestuje kvóty  
`mkfs` ... make file system  
`mkfs -m /dev/vg01/rdatavol` ... ukáže parametry FS na LV `datavol`  
`mkfs -F vxfs -o ninode=unlimited,bsize=1024,version=6,inosize=265,logsize=2048,largefiles /dev/vg01/rdatavol 16384` ... vytvoří FS na `datavol` s konkrétními parametry  
`mediainit -S -c 0 -t 3 /dev/disk/disk1` ... přemaže zařízení 3x samými nulami, zničí FS a všechna data  
`mount -F cdfs -o ro,cdcase,rr /dev/disk/disk1 /dvd` ... namountuje CD/DVD  
`mount -F lofs /data /optdata` ... připojí připojený FS `/data` také na `/optdata` – podobně jako `ln -s /data /optdata` (Loopback FS)  
`mount -F memfs -o size=1g -o ninode=1024 /tmp` ... připojí FS `/tmp` typu RAM disk, max. velikost 1g, max. 1024 souborů (potřebuje balíček MemFS)  
`newfs /dev/rdisk/hdisk3` ... vytvoří nový file system HFS nebo VxFS na `hdisk3`, podle definice v `/etc/default/fs`  
`newfs_hfs` ... vytvoří HFS FS  
`newfs_vxfs` ... vytvoří VxFS (JFS – Journaled FS)  
`newfs -F hfs -R 1024 /dev/rdisk/disk2` ... vytvoří HFS na začátku `disk2` a nechá 1024 MB na konci volné pro swap  
`pvcreate -B /dev/dsk/c2t6d0; mkboot /dev/dsk/c2t6d0` ... vytváření bootovacího záznamu  
`swlist -l product OnlineJFS*` ... zjistí, zda je nainstalováno online měnění velikosti FS  
`tunefs` ... nastavení parametrů FS  
`/sbin/fs/vxfs/vxfsconvert /dev/vg01/rdatavol` ... převede FS HFS na VxFS. Je potřeba minimálně 15 % volného místa a po konverzi `fsck`  
`vxtunefs` ... nastavení parametrů VxFS FS  
`vxumount -o force /data` ... odmountuje hrubým způsobem (zabije procesy) FS `/data`  
`vxupgrade -n 7 /data` ... upgraduje verzi specifikace JFS/VxFS FS `/data` na verzi 7  

## Swap

`swapon /dev/rdisk/disk4` ... vytvoří swap na `disk4`  
`swapon -e /dev/rdisk/disk2` ... předtím jsme nechali na konci 1 GB místa. Tímto tam uděláme ze zbytku swap  
`swapon -p 4 -l 1024m /data` ... vytvoří swapovací místo velké až 1024 MB, priorita swapování 4 (standardně 1) v adresáři `/data`  
`swapoff /dev/rdisk/disk4` ... (11i v3) zruší používání `disk4` jako swap  
`swapinfo` ... informace o jednotlivých zařízeních swapu a jejich využití  

## LVM - Logical Volume Manager

`lvmadm -t` ... ukáže, jaké verze LVM podporuje OS a jaké parametry LVM  
`lvmadm -l` ... (11i v3) ukáže, které disky jsou PV a ve kterých VG jsou  
`strings /etc/lvmtab` ... ukáže, které disky jsou PV a ve kterých VG jsou  
`swlist -l fileset -a state LVM.LVM-MIRROR-RUN` ... HP < 11i v3 ukáže, zda je koupena licence na mirrorování  
`swlist -l fileset -a state LVM.LVM-MIRROR-RUN LVM-MirrorDisk.LVM-MIRROR` ... (11i v3) ukáže, zda je koupena licence na mirrorování  
`swlist B9116* T277[1-7]*` ... ukáže, zda je koupena licence na Veritas online LVM  
`swlist Base-VxVM-50 Base-VXVM` ... zjistí, zda jsou nainstalované balíčky pro Veritas LVM

## LV - Logical Volume

`lvdisplay /dev/vgdata/swapvol` ... (logical volume display) ukáže hlavičku LV `swapvol` z VG `vgdata`  
`lvdisplay -v /dev/vg02/lv02` ... ukáže podrobné informace o LV `lv02` z VG `vg02`  
`lvcreate -L 16 -n swapvol vg01` ... (logical volume create) vytvoří LV `swapvol` v VG `vg01` o velikosti 16 MB  
`lvcreate vg01` ... vytvoří LV `lvol0x` (x nejmenší nepoužité číslo ve VG) ve VG `vg01` o velikosti 0 MB  
`lvlnboot`  
`lvextend -L 16 /dev/vg01/datavol /dev/disk/disk1` ... (logical volume extend) zvětší LV `datavol` ve `vg01` **na** 16 MB, přidá místo z PV `disk1`  
`lvreduce -L 8 /dev/vg01/rdatavol` ... (logical volume reduce) zmenší LV na 8 MB, nebo ubere mirror  
`lvremove /dev/vg01/datavol` ... smaže LV `datavol`  
`lvrmboot`  

## VG - Volume group

`vgcfgrestore -n vg00 /dev/dsk/c2t0d0` ... obnoví nastavení nově vyměněného PV (musí být neaktivní)  
`vgchange -a y datavg` ... přepne VG `datavg` do vary on (aktivní VG)  
`vgcreate vgoracle /dev/disk/disk2 /dev/disk/disk3` ... (volume group create) vytvoří VGDA na discích `disk2`, `disk3` a přiřadí je do `vgoracle`. Na 11i v3 vytvoří i DSF soubory  
`mkdir /dev/vg02; mknod /dev/vg02/group c 64 0x020000; chown -R root:sys /dev/vg02; chmod -R 755 /dev/vg02; vgcreate vg02 /dev/dsk/c0t1d1 /dev/dsk/c1t1d1` ... na HP < v3 připraví DSF a vytvoří VG. `0xXX` je pořadí VG. Pokud je více cest k disku, přidají se všechny  
`vgchange`  
`vgchange -a n vg01` ... deaktivuje VG `vg01`  
`vgcreate -V 2.1 -S 1t -s 4 vg01 /dev/disk/disk1` ... vytvoří VG verze LVM 2.1, maximální velikost VG 1 TB, velikost Physical Extent 4 MB  
`vgdisplay` ... (volume group display) ukáže všechny VG (jen hlavičky)  
`vgdisplay -v vg02` ... ukáže všechny informace o VG `vg02`, včetně LV a PV  
`vgexport vg01` ... exportuje (zruší definice v OS) VG `vg01`, dá se opět importovat  
`vgextend vg01 /dev/disk/disk3` ... přidá do VG `vg01` disk `disk3`  
`vgimport`  
`vgreduce vg01 /dev/disk/disk3` ... odebere `disk3` z VG `vg01`  
`vgremove vg01; rm -ir /dev/vg01` ... smaže VG `vg01` (je třeba vymazat i DSF, v 11i v3 přepínač `-X`)  
`vgscan -apv` ... oscanuje PV všech VG a znovu vytvoří `/etc/lvmtab`  
`vgsync vg00` ... synchronizuje VG `vg00`  

## PV - Physical Volume

`pvchange -a n /dev/dsk/c2t0d0` ... nastaví PV `c2t0d0` jako neaktivní  
`pvcreate /dev/rdisk/disk5` ... (physical volume create) vytvoří PV (na začátku disku LVM hlavičku) a připraví disk na vložení do VG  
`pvcreate -f /dev/rdsk/c1d1t1` ... vytvoří PV, pokud na disku už někdy PV existoval (přepíše jej)  
`pvdisplay /dev/disk/disk1` ... (physical volume display) ukáže hlavičku PV `disk1`  
`pvdisplay -v /dev/dsk/c1t1d1` ... ukáže podrobné informace o PV `c1t1d1` včetně jednotlivých extentů z LV  
`pvmove /dev/disk/disk3 /dev/disk/disk2` ... přesune všechny fyzické extenty z `disk3` na `disk2`  

## [Veritas LVM](/veritas/fs.html)

`vxinstall` ... nastartuje Veritas VxVM moduly – startuje se poprvé, když se instaluje VxVM  
`/opt/VRTSob/bin/vea` ... grafické nastavování VxVM  
`vxdisk list` ... seznam PV (disků ve Veritas VM)  
`vxprint -g rootdg` ... informace o `rootdg`  

## Storage

`scsimgr get_attr -a wwid -H 64000/0xfs00/0x4` ... vypíše WWID (HP-UX 11r3)  
`scsimgr get_attr -a lunid -H 1/0/2/1/0.0x50001fe15003112c.0x4001000000000000` ... vypíše LUNID (HP-UX 11r3)  
`spmgr`  
`autopath`  

## boot disk

[boot proces](manage.html#boot), [MP - Management processor](mp)  
`lvlnboot -v` ... ukáže boot definice spouštěcího disku  
`lifls /dev/rdisk/diska` ... u PA-RISC ukáže obsah bootovací oblasti  
`lifcp /dev/rdisk/diska:AUTO -` ... ukáže obsah souboru AUTO ve startovací LIF oblasti disku  
`idisk /dev/rdisk/diska` ... ukáže jednotlivé EFI oddíly disku  
`idisk -wf /tmp/idf /dev/rdsk/c0t1d0` ... přepíše EFI strukturu disku (100 MB 1. EFI oddíl, 400 MB 3. EFI oddíl)  
`idisk -e -l /dev/rdsk/c0t1d0` ... překopíruje HP strukturu (`hpux.efi`) z `/usr/lib/efi` do 1. systémového EFI oddílu  
`efi_ls -d /dev/rdisk/diska_p1 /efi/hpux` ... vylistuje soubory v 1. EFI oddílu v adresáři `\efi\hpux`  
`efi_cp -d /dev/rdisk/diska_p1 -u /efi/hpux/auto /dev/tty` ... zobrazí obsah souboru `auto`  
`efi_cp -d /dev/rdisk/diska_p1` [`/tmp/ftp.efi`](http://www.intel.com/technology/efi) `/efi/hp/tools/network/ftp.efi` ... zkopíruje soubor `ftp.efi` s FS do 1. EFI oblasti  
`mkboot -a "boot vmunix -lq" /dev/rdisk/diska_p1` ... změní obsah souboru `auto` či `AUTO` v bootsektoru (PA-RISC i Integrity)  
`setboot` ... ukáže obsah NVRAM, z kterého disku se bude startovat systém (PA-RISC i Integrity)  
`setboot -a x/x.x.x` ... změní alternativní cestu k boot disku (PA-RISC i Integrity)  
`setboot -h x/x.x.x` ... změní HA alternativní cestu k boot disku (PA-RISC i Integrity)  
`setboot -p x/x.x.x` ... změní primární cestu k boot disku (PA-RISC i Integrity)  

## System backup

`fbackup -f - -i /var` ... zazálohuje `/var`, výstup jde na standardní výstup  
`frecover -R -f /dev/rmt0` ... obnovení všech souborů ze zálohy na pásce  

`dump /usr` ... zazálohuje FS `/usr` na pásku  
`restore` ... obnoví FS z pásky  

`rdump`, `rrestore`  
`vgcfgdump`, `vgcfgrestore`  

`tar cf /dev/rmt/0m /var`  
`mt -f /dev/rmt/0mn rew`  
`mt -f /dev/rmt/0mn fsf 1`  
`tar xvf /dev/rmt/0m soubor`  

## Omniback

`mc -r DS` ... (media changer) vypíše stav měniče médií  
`omniabort -ses 2008/08/05-28` ... přeruší backup  
`omnistat` ... (omnibackup status) vypíše stav backupu  
`omnidb` ... přístup k databázi Omnibackupu  
`omnidb -ses 2008/08/05-28 -rep | more` ... vypíše statistiky  
`omnidatalist`  
`omnidatashedule`  
`omnidbcheck -extended`  
`omnimm` ... ovládání médií Omnibackupu  
`omnimm -eject ESL9322 42 86 37 10` ... (omniback media manager)  
`xomni`  

## Ignite backup - bootovatelny backup

`swlist IGNITE` ... zjistí, zda je nainstalovaný Ignite  
`/opt/ignite/recovery/mnt_essentials` ... defaultní definice include – co je zahrnuto v backupu  
`/var/opt/ignite/recovery/archive_content` ... další definice pro Ignite páskový backup  
`/var/opt/ignite/client/recovery/archive_content` ... další definice pro Ignite síťový backup  
`/var/opt/ignite/recovery/latest/recovery/latest/recovery.log` ... log Ignite  
`/var/opt/ignite/clients/clients/client/recovery/latest/recovery.log` ... log pro net Ignite backup  
`crontab -l | grep -i sauv_ignite`  
`crontab -l | grep -i /usr/local/bin/sauv_system`  
`/opt/ignite/bin/make_tape_recovery` ... vytvoření Ignite backupu na pásku  
`make_tape_recovery -x include=/home/root -x inc_cross /data` ... vytvoří Ignite backup včetně `/home/root` a včetně FS `/data`  
`make_tape_recovery -x inc_entire=vg00 -x exclude=/tmp` ... zazálohuje celý VG `vg00` kromě `/tmp`  
`make_tape_recovery -a /dev/rtape/tape00_BESTn -d "Název archivu"` ... zazálohuje na pásku `tape00`, nastaví nepřevíjet, popis bude "Název archivu"  
`make_net_recovery -s server.com -n3 -d "popis"` ... vytvoří zálohu na server `server.com`, nechá na serveru 3 poslední zálohy, popis bude "popis"  
`make_media_install` ... vytvoří bootovatelné DVD z net Ignite backupu  
`make_sys_image` ... klonování systému na jiný server  

## [DRD](http://docs.hp.com/en/5992-6590/index.html) - Dynamic Root Disk - 11i v2, 11i v3

`swinstall -s /tmp/DynRootDisk*.depot DynRootDisk` ... nainstaluje DRD  
`/var/opt/drd/drd.log` ... logy DRD  
`ftp://ftp.itrc.hp.com/export/DRD/drd_unsafe_patch_list` ... nebezpečné balíčky, které se nedoporučuje patchovat na klonech přes DRD  
`drd clone -t /dev/dsk/c1d1t1 -x overwrite=true` ... udělá klon `vg00` na `c1d1t1`, přepíše, když tam je LVM nebo klon  
`drd clone -t /dev/disk/disk2 -x mirror_disk=/dev/disk/disk3` ... vytvoří mirrorovaný klon `vg00` na `disk2` a `disk3`  
`drd status` ... ukáže informace o klonech `vg00`, co je aktivní, datum klonu atd.  
`drd mount` ... namountuje klon `vg00` do `/var/opt/drd/mnts/sysimage_001`  
`drd umount` ... odmountuje klon `vg00`  
`drd activate` ... aktivuje klon současně nabootovaného `vg00` – po restartu se nastartuje z klonu a ten bude `vg00`  
`drd deactivate` ... deaktivuje aktivovaný klon – po restartu nabootuje současné `vg00`  
`drd runcmd [swinstall|swremove|swlist|swmodify|swverify|swjob|kctune|update-ux|view]` ... spustí specifikované příkazy na klonu  
`drd runcmd swinstall -s server:/mydepot PHSS_NNNNN` ... nainstaluje na klonu soubory z `/mydepot` (ne z klonu)  
`drd mode -?` ... ukáže volitelné přepínače  

## Rozšíření LV

`/usr/sbin/cmviewcl` ... kontrola clusteru  
`bdf /opt`  
`lvdisplay /dev/vg00/lvol6`  
`vgdisplay /dev/vg00`  
`swlist -l product | grep -i online` ... zjistí, zda lze rozšířit online  
`lvextend -l 239 /dev/vg00/lvol6`  
`fsadm -F vxfs -b 978944 /opt` ... pokud lze rozšířit online  
`umount /dev/vg00/lvol6; extendfs /dev/vg00/lvol6; mount /dev/vg00/lvol6` ... pokud nelze rozšířit online  

**Pokud je cluster:**  
`vgexport -v -s -p -m vg01.map vg01` ... na node A a zkopírovat `vg01.map` na node B  
`ll /dev/vg01` ... na node B (zkontrolovat minor number pro `vg01`, např. `0x010000`)  
`vgexport vg01` ... na node B  
`mkdir /dev/vg01` ... na node B  
`mknod /dev/vg01/group c 64 0x010000` ... na node B  
`vgimport -v -s -m /tmp/vg01.map vg01` ... na node B  
Zkontrolovat `/etc/lvmtab` a ujistit se, že se `vg01` změnila ... na node B  

## Zrcadlení VG00 - PA-RISC

`pvcreate -fB /dev/rdisk/diskb` ... vytvoří PV s místem pro LIF (boot sektor)  
`vgextend vg00 /dev/disk/diskb` ... rozšíří VG o PV  
`mkboot /dev/rdisk/diskb` ... vytvoří LIF boot sektor  
`lifls /dev/rdisk/diskb` ... ověří, že LIF byl vytvořen  
`mkboot -a "hpux -lq" /dev/rdisk/diska` ... vypne quorum na `diska`  
`mkboot -a "hpux -lq" /dev/rdisk/diskb` ... vypne quorum na `diskb`  
`lifcp /dev/rdisk/diska:AUTO -` ... ověří, zda je quorum vypnuté  
`for lv in /dev/vg00/lvol*; do lvextend -m 1 $lv; done` ... zazrcadlení jednotlivých LV  
`lvlnboot -R /dev/vg00` ... zaktualizuje se LVM Boot Disk Reserved Area (BDRA)  
`lvlnboot -v` ... zobrazí obsah BDRA  
`echo "1 /dev/disk/diskb" >> /stand/bootconf` ... přidá záznam do souboru `bootconf`, který využívá `swinstall` při update jádra  
`setboot -h 0/0/10/0/0.0.0xa.0x0` ... nastaví `diskb` v NVRAM jako druhý bootovatelný disk  
`setboot` ... zobrazí NVRAM  
`reboot -ry 0` ... reboot  
`echo boot_string/S | adb /stand/vmunix /dev/kmem` ... ověří, že se bootovalo z nového zrcadla  

## Zrcadlení VG00 - Integrity

`idisk -wf /tmp/idf /dev/rdisk/diskb` ... vytvoří EFI oddíly na disku b  
`idisk /dev/rdisk/diskb` ... ukáže EFI oddíly na disku b  
`insf -eC disk` ... vytvoří se DSF device files pro nové oddíly  
`ioscan -fun /dev/dsk/cxtxdx` ... vylistuje nová zařízení 11i v1, v2  
`ioscan -m lun /dev/disk/diskb` ... vylistuje nová zařízení 11i v3  
`mkboot -e -l /dev/rdisk/diskb` ... nahraje HPUX soubory do `\efi\hpux`  
`efi_ls -d /dev/rdisk/diskb_p1 /efi/hpux` ... vylistuje soubory `hpux`  
`mkboot -a "boot vmunix -lq" /dev/rdisk/diska[b]` ... nastaví parametr `\efi\hpux\auto` na disku `a` a `b`  
`efi_cp -d /dev/rdisk/diska_p1 -u /efi/hpux/auto /dev/tty` ... ukáže nastavení `\efi\hpux\auto`  
`pvcreate -fB /dev/rdisk/diskb_p2` ... vytvoří PV s místem pro LIF (boot sektor)  
`vgextend vg00 /dev/disk/diskb` ... rozšíří VG o PV  
`for lv in /dev/vg00/lvol*; do lvextend -m 1 $lv; done` ... zazrcadlení jednotlivých LV  
`lvlnboot -R` ... zaktualizuje se LVM Boot Disk Reserved Area (BDRA)  
`lvlnboot -v` ... zobrazí obsah BDRA  
`echo "1 /dev/disk/diskb_p2" >> /stand/bootconf` ... přidá záznam do souboru `bootconf`, který využívá `swinstall` při update jádra  
`setboot -h 0/0/10/0/0.0.0xa.0x0` ... nastaví `diskb` v NVRAM jako druhý bootovatelný disk  
`setboot` ... zobrazí NVRAM  
`reboot -ry 0` ... reboot  
`echo boot_string/S | adb /stand/vmunix /dev/kmem` ... ověří, že se bootovalo z nového zrcadla  

## Zrušení zrcadlení VG00 - Integrity

`for lv in /dev/vg00/lvol*; do lvreduce -m 0 $lv; done` ... zrušení zazrcadlení jednotlivých LV  
`vgreduce vg00 /dev/disk/diskb_p2`  
`pvremove /dev/rdisk/diskb_p2`  
`rmsf /dev/*disk/diskb_p*`  
`lvlnboot -R`  
`mkboot -a "boot vmlinux" /dev/rdisk/diska`  
`grep -v "diskb" /stand/bootconf > a; mv a /stand/bootconf`  
