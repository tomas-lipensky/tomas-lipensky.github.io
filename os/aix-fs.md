---
title: AIX - Souborové systémy, LVM, disky
---

## Přístupy k souborům

`aclget soubor` ... (Access control get) informace o přístupu k souboru  
`aclput -i /tmp/acl.txt -R /tmp` ... nastaví ACL definované v `/tmp/acl.txt` (může být výstup z `aclget`) rekurzivně na `/tmp`
[`acledit`](http://www-01.ibm.com/support/knowledgecenter/ssw_aix_71/com.ibm.aix.cmds1/acledit.htm) `/tmp` ... zapne interaktivní editování ACL práv pro `/tmp`  
`istat 1235 /dev/lv_cog` ... informace o inode 1235  
`find /Cognos -inum 1235` ... najde, jaký soubor je inode 1235  
`pg` ... vypíše obsah souboru s pauzou na konci stránky  
`fuser` ... identifikuje, který proces používá tento soubor  
`fuser -dV /var` ... ukáže, které procesy na FS `/var` mají otevřený nějaký neexistující soubor  
`fuser -cux /var` ... ukáže všechny procesy, co užívají `/var`  
`filemon` ... monitorování file systému – statistika využití (`trcstop` zastaví `filemon`)  
`iostat` ... statistika využívání disků  
`j2edlimit -l -u /PMSASNDF` ... zobrazení, kdo má jakou kvótu na FS  
`trcstop` ... zastaví `filemon` monitoring  
`update` ... každých 30 sekund sync  
`dircmp` ... (directory compare) porovnává adresáře  
`uucp` ... kopíruje soubory na jiný unixový systém  
`uuto/uupick` ... kopíruje na jiný, z jiného Unixu  

## Informace o fyzických discích

`ipl_varyon -i` ... seznam hdisků, informace o PVID a jestli jsou bootovatelné  
`lsdev -Cc adapter` ... seznam řadčů  
`lsdev -Cc disk` ... seznam disků  
`lsdev -p hdisk0` ... který adaptér ovládá disk `hdisk0`  
`lsdev -C -c disk -S a -F 'name class subclass location parent'` ... ukáže disky i s rodiči  
`lsparent -Pl scsi0` ... které disky ovládá řadč `scsi0`  
`lscfg | grep disk` ... názvy disků  
`lscfg -vl hdisk0` ... podrobné informace o disku `hdisk0`  
`lsattr -El hdisk0` ... nastavení driveru disku `hdisk0`  
`lspath` ... který řadč ovládá který disk  
`/lq`  

## Fibre Channel, [SDD](http://kutngedg.homelinux.org/blog/?cat=5&paged=2) (Storagesystem Device Driver), [SDDPCM](http://doc-tcpip.org/Aix/aix.mpio_sdd.html) (Path Control Module) - MPIO

`lsattr -El dpo` ... informace o DPO (Data Path Optimiser)  
`lsattr -El vpath5` ... informace o vpath  

**SDD**  
`dpovgfix` ... opraví volume group, která má obojí – hdisky i vpathy  
`extendvg4vp` ... extenduje volume group o vpathy  
`fget_config -vA` ... informace o discích v diskových polích  
`fcstat fscsi0` ... stav a statistiky řadče pro Fibre Channel `fscsi0`  
`hd2vp` ... konvertuje hdisky na vpathy  
`lscfg -l fcs0 -vps | grep Network` ... vypíše WWN číslo Fibre Channel karty (jako MAC u síťovky)  
`lsattr -El fscsi0 | grep attach` ... ukáže, zda je připojený k FC switchi  
`lscfg -l hdisk21 -vps` ... ukáže S/N atd. LUN ID = poslední 3 číslice z SN a 4 čísla v Z1  
`lsvp -a` ... výpis jednotlivých cest a harddisků ve Fibre Channel  
`lsvp -d` ... seznam pozic v jednotlivých bay ve Fibre Channel  
`lsvpcfg` ... seznam nastavení virtual path, přiřazení VG atd.  
`manage_disk_drivers` ... seznam ovladačů pro diskové pole  
`mkvg4vp` ... vytvoří SDD volume group (z vpathů)  
`mpio_get_config -vA` ... informace o nastavení MPIO  
`querysn` ... ukáže sériová čísla zařízení  
`/usr/bin/sddpcm_get_config -Av` ... informace o discích v diskových polích  
`vp2hd` ... převede vpathy na hdisky  

`SDclient` ... grafické ovládání storage DSxxxx  
`/opt/ibm/dscli` ... textové ovládání storage DSxxxx  

```txt
2105 ==> ESS (mit FC ==> Fiber Channel connected, sonst SCSI)
2107 ==> DS8000
1750 ==> DS6000
2145 ==> SAN Volume Controller Device
2062 ==> SAN Volume Controller for Cisco MDS 9000
```

addpaths - Fügt einem bestehenden vpath-Device weitere Pfade zu. Das Kommando ist dynamisch, der vpath ist aktiv und im Status "available".
`addpaths` ... přidá nové cesty  
cfallvpath - Legt das SDD Pseudo-Device dpo an sowie alle vpath Devices.
`cfallvpath` ... fast-path configure method – nakonfiguruje SDD pseudo parent `dpo` a všechna vpath zařízení.  
chgvpath - Ändert vpath Attribute.
`chgvpath` ... mění vpath atributy  
datapath - Eine Administrations-Konsole für den SDD Treiber.
lquerypr - Zeigt und setzt persistente Reservierungen (SCSI Locks).
lsvpcfg - Zeigt die Zuordnung Platte - vpath Device.
querysn - Zeigt die serielle Nummer der Devices.
mkvg4vp - Legt SDD Volume Groups an.
extendvg4vp - Erweitert SDD Volume Groups.
dpovgfix - Repariert eine SDD Volume Group, die gemischte hdisk / vpath Devices aufweist.
pathtest - Umfangreiches Tool zum Testen und Debuggen.
`pathtest -d 20` ... otestuje a trasuje cesty  
`datapath query device`  
`datapath query adapter` ... (SDD) seznam řadčů pro Fibre Channel  
`datapath query device` ... seznam zařízení pro FC  
`datapath query essmap|grep hdisk1667` ... informace o disku ve Fibre Channel  
`lquerypr` ... ukazuje a mění rezervační status (SCSI Locks).
`lquerypr -Vh /dev/hdisk` ... ukáže reserved status  
`lquerypr -rh /dev/hdisk` ... vyprázdní reserved status  

**SDDPCM**  
pcmsrv - Deamon, der die Pfade überwacht.  
`pcmpath` ... info a změna SDDPCM zařízení  
`pcmpath query device` ... seznam SDDPCM zařízení  
pcmquerypr - Zeigt und setzt persistente Reservierungen (SCSI Locks).  
sddpcmke - Kernel-Extension. Stellt System-Calls zum Management der Pfade zu Platten auf Storage Boxen zur Verfügung.  
sdduserke - API zu dieser Kernel Extension.  
pcmgenprkey - Generiert Keys zur Reservirung von Platten und zeigt bestehende Keys.  
relbootsrv - Hebt SCSI-2 Reservierungen auf.  
sddpcmgetdata - Sammelt Debug-Information und Traces (File sddpcmdata_hostname_time.tar).  
pdmtest - Umfangreiches Tool zum Testen und Debuggen.  

**ESS**  
[lsess](http://unix.derkeiler.com/Mailing-Lists/AIX-L/2005-10/0037.html)  

**[ssa](http://www.alanward.info/Glossary/S/SSA.html)**
`diag -> Task Selection -> SSA Service Aids -> Set Service Mode` ... sériová čísla disků  
`lsdev -C -t hdisk -c disk -s ssar -H` ... ukáže SSA disky  
`ssaadap -l hdisk59` ... ukáže, na kterém adaptéru je zapojen disk 59  
`ssaconn -l pdisk59 -a ssa2` ... ukáže, jak je zapojen SSA disk v SSA poli  
`ssadisk -a ssa0 -L` ... seznam disků na SSA  
`ssaxlate -l hdisk5` ... info o SSA disku `hdisk5`  
[`ssaload`](http://www.alanward.info/Glossary/S/SSA_Commands/ssaload.htm) ... nahraje mikrokód na SSA disk  
`ssa_fw_status -a ssa0` ... ukáže stav baterie pro `ssa0`  

**SCSI X-PCI RAIDs**  
`sisraidmgr -L -j1 -l sisioa0` ... výpis RAID zařízení pod řadčem `sisioa0`
`sisraidmgr -h` ... help k práci s RAID poli  
`ssaraid` ... SSA RAID  

**SVC**  
`$SVCCLI svcinfo lsvdisk | grep 600507680190025518000000000009E4` ... zjistí, zda je přiřazený disk s následujícím SCSI ID  
`$SVCCLI svcinfo lsvdiskhostmap vdisk1465` ... informace o disku 1465  

## Storage

[`/tmp/emc/emcgrab/emcgrab.sh`](http://www.aixhealthcheck.com/blog?id=48) ... ukáže všechny informace týkající se EMC storage – FC, LUNů atd.  

## PV

`chpv -a n hdisk1` ... (change of physical volumes) nastaví allocation permission=no  
`getlvcb -TA hdisk3` ... získá Logical Volume Control Block – informace o LVM – VGDA/VGSA  
`lspv` ... (list of physical volumes) seznam a informace o PV  
`migratepv (-l lv01) pv1 pv2` ... (migrate physical volumes) přenese `lv01` z `pv1` na `pv2`  
`readvgda -v3 hdisk19` ... přečte VGDA (volume group descriptor area) z PV  

## VG

`chvg` ... změní volume group  
`exportvg` ... exportuje volume group  
`extendvg` ... rozšíří volume group  
`extendvg4vp -f datavg vpath32` ... rozšíří VG o virtuální cestu  
`importvg` ... importuje volume group  
`mirrorvg` ... zrcadlí volume group  
`mkvg` ... vytvoří volume group  
`lsvg` ... zobrazí volume groups  
`lsvg -p VGrupa` ... ukáže PV, které používá `VGrupa`  
`lsvgfs rootvg` ... ukáže filesystémy VG `rootvg`  
`lvmstat -v rootvg` ... ukáže statistiky o VG `rootvg`  
`reducevg` ... zmenší volume group  
`reorgvg` ... reorganizuje VG pro lepší výkon  
`restvg -q -f /tmp/zaloha hdisk1` ... obnoví VG ze souboru `/tmp/zaloha` na `hdisk1`  
`splitvg` ... snapshoty  
`syncvg` ... (Synchronize Volume Groups) synchronizuje VG, PV nebo LV  
`syncvg -l` ... synchronizuje LV, které jsou ve stavu „stale“ – nesynchronizované  
`synclvodm` ... synchronizuje LVM a ODM informace  
`unmirrorvg` ... zruší zrcadlení volume group  
`varyonvg` ... aktivuje deaktivovanou volume group, nebo ji reaktivuje (synchronizuje)  
`varyoffvg` ... deaktivuje volume group  
`readvgda` / `lquerypv` / `lqueryvg` ... ověří integritu VG

## LV

`extendlv` ... rozšíří logical volume  
`getlvcb -AT lvname` ... detailní informace o LV `lvname`  
`lslv` ... zobrazí logical volumes  
`lvmstat -l hd8` ... (statistics of logical volumes) statistiky o `hd8`  
`cplv -v newvg -y newlv oldlv` ... (copy logical volumes) – zkopíruje LV `oldlv` na `newlv` ve VG `newvg`  
`chlv` ... nastavuje parametry  
`migratelp` ... (migrate logical partition) přemístí LP na jiný PV  
`mklv` ... vytvoří logical volume  
`mklv -t jfslog -y jlog` ... vytvoří zařízení LV typu `jfslog` se jménem `/dev/jlog`  
`mklvcopy` ... (make logical volume copy) mirroring LV (1–3 kopie)  
`rmlv` ... (remove logical volume)  
`rmlvcopy` ... (remove logical volume copy)  
`synclvodm` ... synchronizuje informace o LV s ODM (object database model) – synchronizuje LVM data a kontroluje integritu FS  
``lquerylv -L $(getlvodm -l hd10opt) -r > /tmp/mapfile`` ... uloží přiřazení LV na jednotlivé PP  
``lreducelv -l `getlvodm -l hd10opt` -s 3 /tmp/mapfile`` ... zrušení všech PP (low-level smazání `hd10opt`)  

### GLVM – Geographical LVM – Metro Mirroring

port: 6192/tcp, může být vary on jen na jednom počítači  

`/usr/sbin/rpvsitename -a 'SITE_NAME'` ... nastaví jméno GLVM serveru  
`/usr/sbin/mkdev -c rpvserver -s rpvserver -t rpvstype -a rpvs_pvid='HDISK_PVID' -a client_addr='RPV_CLIENT_IP' -a auto_online='y'` ... nastaví server  
`/usr/sbin/mkdev -c disk -s remote_disk -t rpvclient -a pvid='PVID' -a server_addr='RPV_SERVER_IP' -a local_addr='RPV_CLIENT_IP' -a io_timeout='180'` ... nastaví klienta  
`lsdev -Cc rpvserver` ... zařízení GLVM serveru  
`lsattr -El rpvserver0` ... atributy  
`lsdev -Cc disk -t rpvclient` ... GLVM disky  
`mount -t glvm` ... připojí GLVM disky  
[`mkcifsmnt`](https://www.ibm.com/support/knowledgecenter/en/ssw_aix_72/com.ibm.aix.cmds3/mkcifsmnt.htm) `-f /mnt -d share1 -h server1 -c user1` ... vytvoří CIFS FS `/mnt` z disku `share1` z Windows počítače `server1` pod uživatelem `user1`  

## FS

`crfs -v jfs -g rootvg -a size=16M -m /home` ... (create filesystem) vytvoří FS na `rootvg` velký 16 MB, vytvoří záznam v `/etc/filesystems`, bude se mountovat do `/home`  
`chfs` ... změní file system  
`chfs -a log=/dev/jlog /FS` ... změní u FS `/FS` parametr `log` na `/dev/jlog`  
`chnfsmnt` ... změní záznam v `/etc/filesystems` pro NFS FS  
`defragfs` ... defragmentuje file system  
`fsck` ... kontrola file systemu  
`istat` ... statistiky i-node  
`logform jlog` ... zformátuje, vyčistí a reinicializuje journal `/dev/jlog` (např. po zvětšení journal FS, ne inline journal log)  
`lsfs -q /var` ... detailní informace o FS `/var`  
`mkfs -V jfs2 /dev/lva` ... vytvoří FS jfs2 na `/dev/lva`  
`mkramdisk 4M` ... (make ram disk) vytvoří ze 4 MB paměti disk `/dev/ramdisk0`  
`mknfsmnt -f backups -d backups -h host -a -S -t rw -w bg -g` ... vytvoří záznam v `/etc/filesystems` pro mountování NFS FS  
`rmnfsmnt` ... smaže záznam z `/etc/filesystems` pro NFS FS  
`ulimit` ... zobrazí a nastaví limity pro FS  

## Paging space

`lsps -a` ... (list of paging space)  
`mkps -s 1 -a rootvg` ... (make paging space) vytvoří paging space na `rootvg` velký 1 PP  
`chps -s 3 paging00` ... (change paging space) změní velikost PS `paging00` o 3 LP  
`chps -d 1 paging00` ... zmenší PS `paging00` o 1 LP  
`rmps paging00` ... smaže PS `paging00`  
`swapoff /dev/paging00` ... vypne PS `/dev/paging00`  
`swapon`  
`vmo -p -o lru_file_repage=0` ... mění parametry paging space  
`vmstat 1` ... každou sekundu informace a statistiky virtuální paměti  

## CD/DVD

`/usr/sbin/diag -c -d cd1 -T format -s initialize`  
`cdeject /dev/cd0` ... vysune CD/DVD  

## System dump

`sysdumpdev` ... práce se system dump FS  
`sysdumpdev -P -p /dev/SysDumpP`  
`sysdumpdev -l` ... ukáže aktivní sysdump disky  
`sysdumpdev -e` ... ukáže potřebné místo na system dump  
`/usr/lib/ras/dumpcheck` ... test, jestli je sysdumpfs dost velký  
`kdb soubor` ... analýza sysdumpu  

## Boot

`bosboot -a` ... vytvoří bootovací obraz a změní bootlist  
`bootlist -m normal -o` ... vylistuje bootlist (jinak mění bootlist)  
`chpv -c hdisk0` ... zruší bootovací záznam na `hdisk0`  
`ipl_varyon -i` ... seznam hdisků, informace o PVID a jestli jsou bootovatelné  

## Magnetické pásky

`lsdev -Cc tape` ... vypíše všechna zařízení pro práci s magnetickou páskou  
`lscfg -vl rmt*` ... vypíše informace o všech mechanikách (serial number, ...)  
`lsattr -El rmt0` ... vypíše informace o první pásce a mechanice  
`tapeutil -f /dev/smc0 devids` ... získá WWN zapsané ve speciálním device file pro dané zařízení (např. `rmt5`)

`tctl -f smc0 status` ... informace o mechanice/pásce  
`tctl` ... ovládá páskovou jednotku  
`mt` ... jako `mctl`  
`tapechk 2` ... přečte 2 bloky z pásky  
`tcopy /dev/rmt0.1 /dev/rmt1.1` ... překopíruje `rmt0` na `rmt1`  

## Zálohování

`ald_disk_copy` ... vytváří klony `rootvg`  
`alt_rootvg_op -q -d hdisk0` ... nastaví jako boot disk `hdisk0` z `ald_rootvg` managementu  
`backup -0 -u -f /tmp/zaloha /usr` ... zazálohuje poprvé (`-0`) FS `/usr` do `/tmp/zaloha` (aktualizuje časy v `/etc/dumpdates`)  
`backup -1 -u -f /tmp/zaloha /usr` ... udělá inkrementální zálohu FS `/usr` do `/tmp/zaloha` oproti první záloze `-0`  
`find /usr -print | backup -i -v -f /dev/rmt0`  
`mksysb` ... vytvoří instalovatelný obraz `rootvg` do souboru, či na bootovatelnou pásku  
`mkszfile` ... posbírá data do `/image.data`  
`savevg -f /tmp/zaloha -i datavg` ... vytvoří zálohu VG `datavg` do souboru `/tmp/zaloha`  
`mkcd` ... (Make CD) vytvoří vícesvazkové CD ze zálohy `mksysb` a `savevg`  
`mkvgdata` ... udělá soubor s nastavením pro `savevg` (`/tmp/vgdata/datavg/datavg/data`)  
`listvgbackup` ... ukáže soubory v existující záloze na `/dev/rmt0`  
`listvgbackup -f /tmp/mksysb.file -l` ... ukáže informace o VG  
`listvgbackup -f /tmp/mksysb.file -r ./etc/resolv.conf` ... obnoví soubor `/etc/resolv.conf` ze zálohy  
`lsmksysb -d /dev/rmt0` ... ukáže obsah zálohy na pásce  
`restorevgfiles` ... obnoví data ze zálohy  
`restore -T -f /tmp/zaloha` ... vylistuje soubory ze zálohy `/tmp/zaloha`  
`restore -xvf /tmp/zaloha` ... obnoví soubory ze zálohy `/tmp/zaloha` a vypíše informace o souborech  
`restvg -q -f /tmp/zaloha hdisk1` ... obnoví VG ze souboru `/tmp/zaloha` na `hdisk1`  
`nim -o define -t mksysb -a server=master -a location=/NIM_filesystem/NIM_client_sysb -a source=NIM_client -a mksysb_flags=eiX -a mk_image=yes NIM_client_sysb` ... nimbackup  
`nim -o lslpp -a filesets='bos.alt_disk_install.rte'` ... ukáže verzi filesetu ve SPOT  
`nim -o update -a packages='bos.alt_disk_install.rte' -a source='[full_path]' -a show_progress=yes [lpp_source]` ... upgrade filesetu ve SPOT  
`nim -o cust -a lpp_source=[lpp_source] -a filesets=bos.alt_disk_install.rte [spot]`  
`lsnim -a if master` ... zobrazí hostname NIM mastera  

## Storage, datová úložiště

[MPIO](http://publib.boulder.ibm.com/infocenter/pseries/v5r3/index.jsp?topic=/com.ibm.aix.baseadmn/doc/baseadmndita/devmpio.htm)

```txt
1724-100 = DS4100 = FAStT 100

1722-600 = DS4300 = FAStT 600

1742-900 = DS4500 = FAStT 900

1814 = DS4700/DS4200

1815 = DS4800

FC 2105 ==> ESS (mit FC ==> Fiber Channel connected, sonst SCSI)
FC 2107 ==> DS8000
FC 1750 ==> DS6000
FC 2145 ==> SAN Volume Controller Device
FC 2062 ==> SAN Volume Controller for Cisco MDS 9000

pcmpath (devices.sddpcm.53.rte)
datapath (devices.sdd.53.rte) - existují zařízení vpathX, která zastupují cesty+disky na Storage

/usr/sbin/pathtest
```

## DOS

`dosdir`  
`dosread`  
`doswrite`  
`dosdelete` (`dosdel`)  
`dosformat`  

`format` ... (format diskette)  
`flcopy` ... (floppy copy)  

### Rozšíření LV

*Zjistit, zda se nejedná o cluster, např. `smitty clverify`. Více v kapitole [manage_diagnose](manage_diagnose.html)*  
`lsvg -l rootvg`  
`lsvg rootvg | grep FREE`  
`extendlv hd4 3`  
`lslv hd4`  
**X** = 1024 * 1024 * (PP SIZE) * (LPs) / 512  
(`extendlv` pokud je AIX v. <= 5.2)  
`chfs -a size=**X** /dev/hd4`  
*Jde-li o cluster, zvětšíme* `smitty hacmp`

### Mirrorování VG vg01 na jiný PV hdisk3

`mirrorvg vg01 hdisk3`

### Odstranění/výměna PV hdisk3 ve VG vg01 za použití náhradního PV hdisk6

`mkdev -c disk -l hdisk6`  
`extendfs vg01 hdisk6`  
`mirrorvg vg01 hdisk6`  
`unmirrorvg vg01 hdisk3`  
`reducevg vg01 hdisk3`

### Nalezení souboru k danému inodu

`find /home -xdev -inum 25 -print`

### SAN Event (Storage Area Network)

`date`  
`errpt`  
`errpt -a`  
`snap -gfiLc`  
`datapath query adapter`  
`datapath query device`  
`fget_config -Av` ... jak je který SAN disk zapojen  
`lsdev -l dac0 -F parent`

### Rozšíření VG o disk v clusteru

```bash
clRGinfo
chdev -l hdisk95 -a pv=yes
extendvg aaa hdisk95
varyonvg -ub aaa
ssh node2 "importvg -L aaa hdisk43" (nebo extendvg aaa hdisk95)
varyon
```

nebo

```txt
HACMP smitty:
---------------------
smitty hacmp
System Management (C-SPOC)
HACMP Logical Volume Management
Shared Volume Groups
Set Characteristics of a Shared Volume Group
Add a Volume to a Shared Volume Group
---------------------
---------------------
smitty hacmp
System Management (C-SPOC)
HACMP Logical Volume Management
Synchronize a Shared Volume Group Definition
---------------------
```

### Rozšíření LV v clusteru

`smitty hacmp -> System management -> HACMP Logical Volume Manager -> Shared Logical Volumes -> Change a shared LV`  
`smitty hacmp -> System management -> HACMP Logical Volume Manager -> Shared Logical Volumes -> Set Characteristics of Shared LV -> Increase the Size of a Shared LV`  
nebo

```bash
lslv aaa
chlv -x 14000 aaa
chlv -u 8 aaa
extendlv aaa 1000 hdisk95 hdisk96
varyonvg -ub aaa
ssh node2 "importvg -L aaa hdisk43" (nebo extendvg aaa hdisk95)
varyon
```

### Rozšíření FS v clusteru

```bash
lsfs -q /abc
smitty hacmp -> System management -> HACMP Volume Manager -> Shared File Systems -> Enhanced JFS -> Change / Show ...
```

### Obnovení smazaného souboru

```bash
istat 1243 /dev/lv_cog # Block Pointer d0450
echo "ibase=16;D0459 | bc # 853072
lsfs -q /Cognos # block size: 4096
echo "853072 * 4096" | bc # 3494182912
dd if=/dev/lv_cog of=/tmp/lost_file skip=3494182912 bs=1 count=41450
```
