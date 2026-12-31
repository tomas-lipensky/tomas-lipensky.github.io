---
title: AIX - LPAR a virtualizace
---

Logické oddíly – LPARy se spravují buď z HMC, nebo z IVM (Integrated Virtual Manager), který má stejnou IP jako VIO  

## Externí odkazy

HMC web klient ... `https://IP` adresa HMC (dříve byl potřeba WebSM)  
IVM (Integrated Virtualization Manager) ... IP adresa VIO serveru  
[IBM Support Fix Central](http://www-933.ibm.com/support/fixcentral/) ... podpora a update  
[IBM System p Support](http://www-947.ibm.com/systems/support/supportsite.wss/brandmain?brandind=5000025)  
[SPT](http://www-947.ibm.com/systems/support/tools/systemplanningtool/) System Planning Tool  
[VIOS](http://www14.software.ibm.com/webapp/set2/sas/f/vios/home.html)  
[Dokumentace k VIOS](http://www14.software.ibm.com/webapp/set2/sas/f/vios/documentation/home.html)  
[CoD - Capacity on Demand](http://www-03.ibm.com/systems/power/hardware/cod/index.html)  
[Linux on POWER machines](http://www-03.ibm.com/systems/power/software/linux/index.html)  
[IBM Power Systems PowerVM](http://www-03.ibm.com/systems/power/software/virtualization/index.html)  
[IBM Power systems - facts and features](http://www-03.ibm.com/systems/power/hardware/reports/factsfeatures.html)  
[IBM Servers - storage](http://www-03.ibm.com/systems/storage/)  
[IBM Support Line Supported Products List](http://www-03.ibm.com/services/sl/products/java2.html)  
[Virtual Networking on AIX 5L](http://www-03.ibm.com/servers/aix/whitepapers/aix_vn.pdf)  
[IBM and Linux](http://www-03.ibm.com/linux/)  
[Redbooks](http://www.redbooks.com): PowerVM Virtualization on IBM System p  
[IBM Product Information Centers](http://www.ibm.com/support/publications/us/library/)  
[Seznam příkazů](http://publib.boulder.ibm.com/infocenter/eserver/v1r3s/index.jsp?topic=/iphcx/hmckickoff.htm)  
[Power 5/6 info](http://publib.boulder.ibm.com/infocenter/pseries/v5r3/index.jsp)  
[IBM System p and AIX Infocenter](http://publib.boulder.ibm.com/infocenter/systems/index.jsp)  
[Santoshovy stránky o AIX a LPARech](http://santosh-aix.blogspot.com/)  
[HMC How to](http://www.unixwerk.eu/aix/hmc-howto.html) ... pěkné HOWTO – příkazy HMC  
[VIO How to](http://www.unixwerk.eu/aix/ios-howto.html) ... pěkné HOWTO – příkazy VIO  
[Seznam HMC příkazů](http://aix4admins.blogspot.cz/2011/08/hmc-command-line-commands-have-help.html) ... velmi přehledné  
[LPAR4RRD](http://www.lpar2rrd.com/install.htm?4.1#fragment-8) – webový interface na získání info z HMC o managovaných strojích  

## LPAR klient – Logical Partition

### AIX

`uname -L` ... ukáže ID a název LPARu  
`lparstat -i` ... informace o LPARu  
`lsdev -Cc disk -s vscsi` ... ukáže všechny virtuální disky (disky z VIOS)  
`lscfg -vpl hdisk2` ... ukáže vitální data virtuálního disku hdisk2, potřebná k identifikaci hdisku na VIOS  
`/usr/sbin/rsct/bin/rmcctrl -z` ... stop RMC démona  
`/usr/sbin/rsct/bin/rmcctrl -A` ... start RMC démona  
`/usr/sbin/rsct/bin/rmcctrl -p` ... povolí RMC démona pro vzdálené spojení z HMC  
`lsrsrc IBM.ManagementServer` ... ukáže HMC, které spravuje LPAR, pokud je nadefinováno (RMC)  
`/usr/sbin/rsrc/install/bin/recfgct` ... reinicializuje celý RMC systém na LPARu  
**[RMC](http://publibn.boulder.ibm.com/doc_link/Ja_JP/a_doc_lib/aixbman/rsct/rscttfrm.htm) (Resource Monitoring and Control), součást RSCT (Reliable Scalable Cluster Technology):**  
`IBM.DMSRM` ... na HMC registruje HMC v NVRAM a zapisuje tam šifrovací klíče  
`IBM.CSMAgentRM` ... na LPARu čte IP adresu HMC a šifrovací klíč z NVRAM na spravovaném systému  
`IBM.DRM` ... na LPARu automatické připojení k HMC s daty od CSMAgenta  
`IBM.ServiceAgent` a `IBM.Sfp` jsou zaregistrovány na HMC  
`LparCMDRm` ... dotazuje LPAR klienta na status  

### Linux

`ls /sys/devices/vio/` ... na Linuxu ukáže označení zařízení  
`ls /proc/device-tree/vdevice/` ... na Linuxu ukáže označení zařízení  
`lsslot -c slot` ... ukáže sloty i virtuálních zařízení  
`/etc/init.d/vpdupdater restart` ... update virtuálních zařízení na Linuxu  
`drslot_chrp_slot -c slot -s U7998.60X.100E7DA-V3-C5 -r` ... odebrání slotu  
`drslot_chrp_slot -c slot -s U7998.60X.100E7DA-V3-C5 -a` ... přidání slotu  
`modprobe hvcs` ... modul pro virtuální konzoli z HMC  
`modprobe ibmveth` ... modul pro síťovou kartu z VIOS  
`modprobe ibmcscsic` ... modul virtuální SCSI adaptér z VIOS  
`modprobe 8021q` ... modul pro VLANy  
`vconfig` ... nastavování virtuálních síťových karet z VIOS  

## HMC – Hardware Management Console

[HMC Scanner](https://www.ibm.com/developerworks/community/wikis/home?lang=en#!/wiki/Power%20Systems/page/HMC%20Scanner) ... Java aplikace na připojení k HMC/IVM a stažení informací o managovaných systémech  
default uživatel/heslo: `hscroot`/`abc123`  
Defaultní IP adresy spravovaných systémů P5 – `192.168.2.147`, `192.168.3.147`, P6 – `169.254.2.147`, `169.254.2.147`

### Virtuální terminály ("~.", "~~." – ukončení terminálu)

`mkvterm -m MSYST1 -p sinalfa2` ... vytvoří nový terminál a přepne do něj
`rmvterm -m MSYST1 --id 1` ... zruší otevřený terminál
`vtmenu` ... interaktivní přepínání do jednotlivých konzolí. Opustí se buď „`~~.`“, nebo „`~.ENTER`“

#### Informace o HMC a správa HMC (defaultní nastavení uživatele: hscroot/abc123)

`asmmenu` ... Advanced System Management
`cpsysplan` ... kopírování sysplanu  
`chhmc -c xntp -s enable` ... povolí NTP službu  
`chhmc -c xntp -s add myserver.ntp.com` ... nastaví NTP server  
`chsyspwd -M MSYST1 -t access --passwd --newpasswd noveheslo` ... změní přístupové heslo k MSYST1  
`chsvcevent -o closeall` ... zavře na HMC všechny události  
`chsvcevent -p 85 -h MOPB4HMC-21 -o close` ... zavře událost 85  
`deploysysplan -f SYSTEM.sysplan -M SYSTEM` ... načte sysplan ze souboru a překonfiguruje P-System SYSTEM  
`hmcshutdown -t 0 -r` ... okamžitý reboot HMC
`lshmc -v` ... ukáže verzi HMC
`lshmc -r` ... ukáže aktuální „remote settings“
`lshmc -n` ... výpis síťového a vzdáleného nastavení HMC
`lshmcusr` ... vypíše vlastnosti (jméno, role a popis) HMC uživatele/uživatelů.
`lslparutil`  
`lsled -r sa -t phys -m MSYST1` ... ukáže stav výstražného světla
`lsrefcode` ... Reference Code History
`lscod` ... Capacity on Demand  
`lsdump`  
`lslic` ... ukáže firmware – Licensed Internal Code
`lslic -M MSYST1 -t disk` ... ukáže nainstalovaný firmware a firmware, který je na disku k dispozici v adresáři /opt/ccfw/data  
`lslic -m 9133-55A-SN65D29DG-ICISTMP -t sys -r ftp -h 192.134.197.57 -u USERID --passwd PASSWORD -d /DIRECTORY` ... ukáže aktuální FW a jaký FW je k dispozici přes FTP  
`lssvcevents` ... ukáže události spravovaných systémů  
`lssvcevents -m USBSV3_B47-9117-MMA-10148DA -t hardware` ... ukáže HW události na managovaném systému  
`lssvcevents -t hardware -d 30 --filter "status=Open"` ... ukáže všechny otevřené události za posledních 30 dní  
`lssysconn -r all` ... ukáže system resources connections – připojené POWER servery včetně parametrů
`lssysplan` ... seznam sysplanů  
`rnvi` ... restricted-nvi – omezený vi editor
`bkprofdata -m MSYST1 -f /mnt/floppy/MyBackup` ... záloha profilů  
`rstprofdata -m MSYST1 -f /var/hsc/profiles/SN/prof1 -l 1` ... kompletní obnovení profilů ze zálohy (l=2 backup priority, l=3 managed syst. priority)  
`ls /var/hsc/profiles/SN/` ... seznam profilů na MSYST1 se sériovým číslem SN  
`chlparutil`, `lslparutil`, `rmlparutil` ... statistiky využívání HMC  
`chhmcusr`, `lshmcusr`, `rmhmcusr` ... user management  
`lshmcusr` ... seznam HMC uživatelů  
`mkhmcusr -u aaa -a hmcsuperadmin --passwd ahoj -M 180` ... vytvoří uživatele aaa se správcovskými právy, heslem ahoj platným 180 dní  
`chhmcusr -u hmcuser1 -t assign -o a -r resourcerole -v lpar_role` ... přidá roli zvanou lpar_role uživateli hmcuser1  
`chhmcusr -u user -t passwd` ... změní uživatelovo heslo  
`chsyspwd` ... změna hesla  
`chsacfg`, `lssacfg` ... mění Service Agent – upozorňování IBM o událostech  
`chsacfg -t email -o enable` ... povolí odesílání mailů v případě problémů
`chsacfg -t email -o setsmtp -h 10.155.54.28 -p 25` ... nastaví SMTP server a port
`chsacfg -t email -o add -a czfrux@cz.ibm.com --events all` ... nastaví e-mailovou adresu
`lssacfg -t email` ... ukáže nastavení odesílání e-mailů
`chsacfg -t email -o test -a all` ... pošle testovací zprávu
`chled -r sa -t phys -m MSYST1 -o off` ... vypne výstražné světýlko  
`mkauthkeys --remove 'joe@somehost'` ... smaže joe@somehost z authorized_keys2  
`mksysplan -m SYSTEM -f SYSTEM.sysplan` ... udělá sysplan (soubor s nastavením) P-Systemu SYSTEM  
`OS_install -o define_resource -a type=AIX -a version=1.5.1.0 -a location=/export/resources/vios15 -a source=/dev/cdrom vios_res_15` ... zkopíruje instalačky VIO serveru z CD na lokální disk  
`rmsysplan` ... mazání sysplanů  
`updhmc -t s -h 10.20.30.40 -u root -p passwd -f /update/HMC_update.zip` ... provede update HMC ze vzdáleného serveru  
`updlic` ... spravuje a upgraduje firmware na spravovaných systémech  
`updlic -m MSYST1 -o k` ... zkusí čitelnost firmwaru na MSYST1  
`updlic -m MSYST1 -o o` ... firmware může spravovat jen OS  
`updlic -M MSYST1 -o h` ... firmware může spravovat jen HMC konzola  
`updlic -M MSYST1 -o c` ... současný (Current) firmware se zkopíruje z Temporary do Permanent  
`updlic -M MSYST1 -o j` ... Reject Firmware – zkopíruje Permanent do Temporary  
`updlic -o a -m 9133-55A-SN65D29DG-ICISTMP -t sys -r disk -l latest -q` ... zjistí, zda poslední upgrade může být concurrent, či disruptivní  
`updlic -o a -m 9133-55A-SN65D29DG-ICISTMP -t sys -r mountpoint -d /home/hscroot/patch -l latestconcurrent` ... Install and Accept aplikuje poslední concurrent FW patch a udělá kopii předchozího T do P  

#### Operace a power management spravovaných systémů a LPARů

`chsysstate -m MSYST1 -r sys -o onstandby` ... přepne ze stavu „Power off“ na standby  
`chsysstate -m MSYST1 -r sys -o onsysprof -f profil1` ... přepne ze stavu „Power off“ na standby/activated – načte uložený profil profil1  
`chsysstate -m MSYST1 -r sys -o on` ... přepne ze stavu „Power off“ na standby/activated – spustí všechny LPARy, které mají nastavený autostart  
`chsysstate -m MSYST1 -r sys -o off (--immed)` ... před užitím nesmí jet LPARy. Po užití se (rychle) přepne systém do „Power off“  
`chsysstate -m MSYST1 -r sysprof -n xyz -o on` ... zapne systémový profil xyz  
`chsysstate -m MSYST1 -r lpar -o shutdown -n pzadm02 (--immed)` ... (okamžité) vypnutí LPARu = `shutdown -hF`  
`chsysstate -m MSYST1 -r lpar -o on -n pzadm02 -f Normal` ... zapnutí LPARu s profilem Normal
`chsysstate -m MSYST1 -r lpar -o shutdown -n frmpqdw00srb2xm --restart (--immed)` ... reboot = `shutdown -r(F)`  
`chsysstate -m MSYST1 -r lpar -o dumprestart { -n Name | --id PartitionID }` ... udělá dump a poté restart LPARu  
`lshwres -m MSYST1 -r mem --level syst` ... podrobné informace o paměti v systému MSTST1  
`lshwres -m MSYST1 -r proc --level syst` ... podrobné informace o procesorech  
`lshwres -m MSYST1 -r io --rsubtype slot` ... podrobné informace o vstupních/výstupních zařízeních  
`lshwres -m HJ4P550B2 -r io --rsubtype slot -F lpar_name,phys_loc,drc_index,description --header` ... ukáže IO zařízení, potřebné informace  
`lshwres -m MSYST1 -r virtualio --rsubtype scsi` ... výpis virtuálních IO zařízení  
`lshwres -m MSYST1 -r virtualio --rsubtype eth --level sys` ... výpis virtuálních síťových adaptérů  
`lshwres -m MSYST1 -r virtualio --rsubtype eth --level lpar` ... výpis virtuálních síťových adaptérů pro jednotlivé LPARy  
`lssyscfg -r sys -F name,state --header` ... ukáže přehled spravovaných POWER systémů a jejich stav
`lssyscfg -m MSYST1 -r lpar -F name,state --header` ... ukáže přehled spravovaných LPARů a jejich stav
`lssyscfg -m MSYST1 -r sys -F active_lpar_share_idle_procs_capable` ... ukáže všechny LPARy na MSYST1 a zda mohou poskytovat nevyužitý vyhrazený procesor  

#### Informace o LPARech

`lscod -m MSYST1 -t hist` ... historie LPARů
`lssyscfg -r sys -F name,type_model,ipaddr,state --header` ... ukáže přehled spravovaných POWER systémů, IP a jejich stav
`lssyscfg -m MSYST1 -r lpar` ... ukáže přehled LPARů ve spravovaném systému MSYST1  
`lssyscfg -m MSYST1 -r lpar -F lpar_name,state` ... ukáže stav LPARů na MSYST1  
`lssyscfg -m MSYST1 -r prof --filter lpar_names=lpar2` ... ukáže přehled profilů oddílů ve spravovaném systému MSYST1  
`lssyscfg -m MSYST1 -r prof -F name,lpar_name,io_slots` ... ukáže seznam profilů a přiřazené karty  
`lssyscfg -r sysprof` ... ukáže přehled systémových profilů  
`lssyscfg -m MSYST1 -r proc --filter "lpar_name=LEF7LPAR2-SINITC3"` ... ukáže přiřazení procesorů danému LPARu  
`lspartition -dlpar` ... seznam LPARů, které podporují DLPAR (dynamic LPAR), ukáže status LPARů, které hlásí RMC (jestli je navázáno spojení)
`lshwres -m MSYST1 -r proc --level lpar` ... nastavení procesorů pro LPARy  
`lshwres -m MSYST1 -r proc --level lpar -F lpar_name,run_procs --header` ... ukáže aktuální počet virtuálních procesorů pro LPARy  
`lshwres -m MSYST1 -r proc --level lpar -F lpar_name,curr_proc_units` ... ukáže aktuální počet využívaných procesorů pro LPARy  
`lshwres -m MSYST1 -r mem --level lpar -F lpar_name,run_mem` ... aktuální počet přiřazené paměti  

#### Měnění, vytváření a mazání LPARů

`chhwres -m MSYST -r proc -id 1 -r prof -i "pend_sharing_mode=keep_idle_procs|share_idle_proc|share_idle_procs|share_idle_procs_always"` ... nastaví sdílení procesorů  
`chsyscfg` ... mění LPARy, profil LPARu či systémové profily  
`chsyscfg -r {lpar | prof | sys | sysprof | frame} {-m managed-system | -e managed-frame} {-f configuration-file | -i "configuration-data"}` ... změní parametry „configuration-data“ nebo configuration-file na managed-system či managed-frame u LPARů, profilů, systémových profilů atd.  
`chsyscfg -m MSYST1 -r sys -i "new_name=sys1,power_off_policy=1"` ... změní power-off politiku na spravovaném systému 9406-570*89320051  
`chsyscfg -m MSTST1 -r prof -i "name=Normal,lpar_name=LEF6LPAR5,proc_mode=shared,min_proc_units=1.0,desired_proc_units=2.0,max_proc_units=4.0,min_procs=1,desired_procs=2,max_procs=4,sharing_mode=cap,uncap_weight=0"`  
`chsyscfg -m MSTST1 -r prof -i "name=Normal,lpar_name=LEF6LPAR5,min_mem=4096,desired_mem=8192,max_mem=12288"` ... změní profil Normal u LPARu LEF6LPAR5
`chsyscfg -r prof -m HJ4P550B2 -i "name=normal,lpar_name=HJ4MESB201,io_slots+=2103000B/none/1"` ... přidá slot 2103000B do profilu  
`mksyscfg` ... vytváří nové LPARy, profily LPARů či systémové profily  
`mksyscfg -m MSYST -r {lpar | prof | sysprof} -i "parametry" -f file` ... vytvoří LPAR, profil, systémový profil na serveru SERVER s parametry „parametry“ nebo ze souboru file  
`mksyscfg -m MSYST -r sysprof -i "name=sysprof1,"lpar_names=lpar1,lpar2","profile_names=prof1,prof1""` ... vytvoří systémový profil  
`mksyscfg -m MSYST -r lpar -i profile_name=prof1,lpar_env=aixlinux,min_mem=1024,desired_mem=2048,max_mem=4096,name=part1` ... vytvoří LPAR  
`mksyscfg -m MSYST -r lpar -i "profile_name=prof1,lpar_env=aixlinux,min_mem=1024,desired_mem=2048,max_mem=4096,name=part1,proc_mode=ded,min_procs=1,desired_procs=1,max_procs=2,sharing_mode=keep_idle_procs"` ... vytvoří LPAR  
`mksyscfg -m MSYST -r lpar -f /tmp/profiles.txt` ... vytvoří LPAR, data načte ze souboru  
`rmsyscfg` ... maže LPARy, profily LPARů či systémové profily  
`rmsyscfg -m MSYST -r {lpar | prof | sysprof} -n name` ... smaže LPAR, profil, systémový profil na MSYST1 se jménem name  
`rmsyscfg -m MSYST -r lpar --id 5` ... smaže LPAR číslo 5  
`rsthwres -r io -m HJ4P550B2 -p HJ4MESB201` ... znovu načte informace o HW  

#### Informace o HW na spravovaných systémech a jejich dynamická změna ([DLPAR](http://www.ibm.com/developerworks/systems/articles/DLPARchecklist.html))

`chhwres -m MSYS1 -r mem -o a --id 1 -q 128 -w 10` ... přidá 128 MB paměti LPARu 1, zkouší to 10 min  
`chhwres -m MSYS1 -r mem -o r -p aix_p1 -q 512 -d 5` ... odebere 512 MB paměti z LPARu aix_p1 a výstup bude v detailu 5  
`chhwres -m MSYS1 -r proc -o a -p lpar1 -q 1` ... přidá jeden procesor LPARu lpar1  
`chhwres -m MSYS1 -r proc -o m -p p1 -t p2 --procs 1 -w 0` ... přesune 1 procesor z p1 do p2, zkouší to, dokud neuspěje  
`chhwres -m MSYS1 -r proc -o m --id 1 --tid 2 --procunits .5` ... převede z LPARu 1 na LPAR 2 0,5 procesoru  
`chhwres -m MSYS1 -r proc -o s -p lpar1 -a "sharing_mode=share_idle_procs_active"` ... dynamicky změní sdílení procesorů  
`chhwres -m MSYS1 -r io --rsubtype slot -o a -p LPAR1 -l 21030003 -w 0` ... přidá LPARu LPAR1 I/O zařízení s DRC indexem 21030003  
`chhwres -m MSYST1 -r hea -o a -p LPAR1 -l 23000020 -physport 0 -g2 --logport 4` ... přidá logický port 4 pro fyzický port 0 patřící skupině 2 HEA adaptéru ID 23000020 LPARu LPAR1  
`chhwres -m MSYST1 -r procpool -o s --poolid 1 -a "new_name=Production,max_pool_proc_units=3,reserved_pool_proc_units=0.5"` ... vytvoří Shared-Processor Pool – skupinu sdílených procesorů  
`chhwres -m MSYST1 -r procpool -o s -p LPAR1 -a "shared_proc_pool_name=Production"` ... přiřazení (klidně i přesunutí z jiné) LPAR1 do procesorové skupiny Production  
`chhwres -m MSYST1 -r procpool -o s -p LPAR1 -a "shared_proc_pool_name=DefaultPool"` ... vyřazení LPAR1 z procesorové skupiny, kde byl  
`chhwres -m MSYST1 -r procpool -o s --poolid 1 -a "new_name=Production,max_pool_proc_units=0,reserved_pool_proc_units=0"` ... zrušení procesorové skupiny  
`lshwres -m MSYST1 -r io --rsubtype {unit | bus | slot | iopool | taggedio}` ... ukáže fyzický hardware na spravovaném systému managed-system  
`lshwres -m MSYST1 -r io --rsubtype slot -F description,unit_phys_loc,bus_id,phys_loc,drc_name,lpar_id,drc_index --header` ... ukáže hardwarové resources – sloty
`lshwres -m MSYST1 -r virtualio --rsubtype {eth | hsl | virtualopti | scsi | serial | slot}` ... ukáže virtuální zařízení na spravovaném systému  
`lshwres -m MSYST1 -r mem --level {lpar | sys}` ... ukáže statistiku paměti na systému či LPARu  
`lshwres -m MSYST1 -r proc --level {lpar | pool | sys}` ... ukáže nastavení procesorů  
`lshwres -m MSYST1 -r hca --level {lpar | sys}` ... ukáže HCA (Host Channel Adapter)  
`lshwres -m MSYST1 -r sni` ... ukáže SNI (Switch Network Interface)  
`lshwres -m MSYST1 -r procpool` ... informace o procesorových skupinách  
`rsthwres` ... vrátí HW resources po dynamických změnách do původního stavu  
`rsthwres -r {io | mem | proc} -m managed-system [{-p partition-name | --id partition-ID}]`  
`schedo -a | grep vpm_xvcpus` ... zjistí, zda je zapnutý VP (Virtual Processor) folding, 0 zapnuto, -1 vypnuto  
`schedo -o vpm_xvcpus=-1` ... vypne VP folding  

DLPAR funguje, když je spojení HMC–Hypervisor, HMC–LPAR a komunikuje RMC.

#### Virtuální a fyzická zařízení pro LPARy

`chsyscfg -m sys1 -r prof -i 'name=server_name,lpar_id=1,"virtual_eth_adapters=596/1/596*0/1,506/1/506*0/1,"'` ... přidá virtuální síťový adaptér  
`596/1/596//0/1`, což říká `slot_number=596`, vyhovuje IEEE, `port_vlan_id=1`, nemá přiřazené žádné VLAN ID, není trunk adaptér, je „required“.  
Syntaxe pro virtual ethernet adapter: `slot_number/is_ieee/port_vlan_id/"additional_vlan_id,additional_vlan_id"/is_trunk(number=priority)/is_required`  

`chsyscfg -m sys1 -r prof -i 'name=server_name,lpar_id=1,"virtual_scsi_adapters=301/client/4/vio01_server/301/0,303/client/4/vio02/303/0"'` ... vytvoří 2 SCSI sloty 301, 303 typu client, nejsou required  

Syntaxe pro virtual SCSI adapter: `virtual-slot-number/client-or-server/supports-HMC/remote-lpar-ID/remote-lpar-name/remote-slot-number/is-required`  
`lshwres -r virtualio --rsubtype scsi -m sys1` ... seznam SCSI virtuálních zařízení v sys1  

## VIO server – Virtual I/O server

[VIOS advisor](https://www.ibm.com/developerworks/community/wikis/home?lang=en#!/wiki/Power%20Systems/page/VIOS%20Advisor) ... VIOS Performance Advisor (příkaz part)  

lsdev, mkdev, rmdev, entstat atd. jsou použitelné z padmina stejně jako z roota na AIXu, jsou však jiné parametry (-l = -dev, -a = -attr atd.). Na VIOS lze přepnout do roota jen pro instalaci „third-party SW“, jinak lze ztratit support  

`installios` ... spustí instalaci VIOS z HMC, nelze z IVM managovaných systémů  

`oem_setup_env` ... pod padmin přepne na uživatele root
`cfgassist` ... konfigurační agent jako smitty – nastavuje pod padminem čas, hesla, bezpečnost, TCP/IP, update  
`chdev -dev en3 -attr netaddr=10.0.0.5 netmask=255.0.0.0 state=up` ... nastaví další síťovou kartu a adresu  
`chdev -dev vscsi0 -attr vscsi_path_to=30 -perm` ... nastaví parametry vscsi0
`chtcpip` ... mění TCP/IP nastavení síťových karet  
`chpath -dev hdisk1 -pdev scsi0 -attr priority=2` ... změní prioritu používání cesty k hdisk1  
`ioslevel` ... ukáže verzi VIO  
`license --accept` ... přijme licenci  
`lsnetsvc ssh` ... informace, zda SSH démon je spuštěný  
`lstcpip` ... jako `netstat -in`, vypíše nastavení síťových karet  
`mirrorios -f hdisk2` ... když jsou ve VG 2 PV, pak mirroruje rootvg VIO serveru na hdisk2  
`mktcpip -hostname VIO1 -inetaddr 1.2.3.4 -start -netmask 255.0.0.0 -gateway 1.2.3.1` ... nastaví síťovou konfiguraci  
`help` ... seznam všech příkazů v padminovi  
`startnetsvc` ... spustí síťovou službu, např. ssh, ldap, telnet  
`stopnetsvc` ... zastaví síťovou službu, např. ssh, ldap, telnet  
`viosecure` ... měnění bezpečnosti VIO serveru  
`viostat` ... ukáže statistiky vytížení CPU a I/O operací na disky  
Pro správu lze využít WebSM menu (properties -> virtual IO Adapter ...)

### Informace o zařízeních

`lsdev -slots` ... (padmin) seznam virtuálních slotů (konvence <20 pro síťové karty, >20 pro harddisky)
`lsdev -virtual` ... ukáže všechna virtuální zařízení – LPARů  
`lsdev -vpd` ... ukáže informace o platformě – procesory, sběrnice, disky – něco jako prtconf  
`lsdev -dev vhost2` ... vypíše konkrétní zařízení – sběrnici vhost2  
`lsdev -dev hdisk2 -vpd` ... vypíše konkrétní zařízení – hdisk2, včetně informací o adrese atd. (vitální informace)  
`lsdev -type adapter|grep en` ... seznam síťových karet
`lsdev -slots` ... ukáže virtuální sloty LPARů (vhost)  
`lsmap` ... výpis závislostí mapování mezi virtuálními a fyzickými zařízeními  
`lsmap -vadapter vhost0` ... výpis virtuálního adaptéru a všech jeho zařízení (vSCSI serveru), značení: typ.model.S/N.číslo_LPARu.slot
`lsmap -all | grep vhost` ... vypíše virtuální stroje
`lsmap -all | grep -p hdisk30` ... ukáže virtuální disk k disku hdisk30
`lsmap -all -net` ... ukáže definované virtuální VLANy  
`lsrep` ... výpis repozitáře „storage volume group“
`lsvopt` ... seznam virtuálních CD/DVD mechanik  
`lsslot -c slot | grep -i hea` ... ukáže všechny integrované HEA (IVE) síťové karty  
`lshwres -m MSYST1 -r hea --rsubtype phys --level sys` ... ukáže fyzické HEA adaptéry  
`lshwres -m MSYST1 -r hea --rsubtype logical --level sys` ... ukáže logické HEA adaptéry  
`lshwres -m MSYST1 -r hea --rsubtype logical --level port --filter "lpar_name=LPAR"` ... ukáže logické HEA porty přiřazené LPARu LPAR  
`lshwres -m MSYST1 -r io --rsubtype slot` ... ukáže I/O sloty  
`oem_setup_env; fget_config -Av` ... ukáže, který disk je z které storage (darX)

#### Upgrade VIOS packu

`updateios -dev /mnt/lpp_source/vios14_fixpack92_lpp -install -accept`  
`reboot`  
`ioslevel` ... napíše verzi VIO

#### VIOS backup/restore

`backupios -file /mnt` ... vytvoří tar soubor obsahující mksysb a jiné
`backupios -file /mnt/VIOS1_newP5_B2_220308.mksysb -mksysb` ... vytvoří jen mksysb soubor

#### Vytvoření virtuálních zařízení pro logické oddíly – SEA

`mkvdev -sea ent0 -vadapter ent10 -default ent10 -defaultid 101 -attr ha_mode=auto` ... vytvoří z fyzické síťové karty ent0 virtuální síťovou kartu ent10, PVID=101 (VLAN).
`mkvdev -sea ent0 -vadapter ent1 ent2 -default ent1 -defaultid 2` ... vytvoří SEA (Shared Ethernet Adapter) ze síťové karty ent0, virtuální karty ent1, ent2 (může jich být až 16)  
`mkvdev -lnagg ent0 ent1` ... vytvoří EtherChannel (link aggregation) ze síťových adaptérů ent0 a ent1  

#### Vytvoření virtuálních zařízení pro logické oddíly – VSCSI – CD/DVD

`mksp -f STORAGEpool1 hdisk1` ... (make storage pool) vytvoří „storage volume group“ STORAGEpool1 z hdisk1  
`mkrep -sp STORAGEpool1 -size 10G` ... (make media repository) vytvoří 10G oddíl „storage logical volume“  
`mkvopt -name aaa -size 4G` ... (make virtual optical disk) vytvoří 4G médium pro CD/DVD v repozitáři  
`mkvdev -fbo -vadapter vhost0` ... (make virtual device) vytvoří fbo (file backed optical) CD/DVD používající virtuální adaptér vhost0  
`loadopt -disk clientData -vtd vopt1` ... načte disk clientData do virtuální CD/DVD mechaniky vopt1, nachází se v /var/opt/STORAGEpool1/  

#### Vytvoření virtuálních zařízení pro logické oddíly – VSCSI – disk z fyzických disků

`mkvdev vdev hdisk1 vadapter vhost1` ... vytvoří virtuální (bootovatelný) disk pro vhost1 z hdisk1  
`mkvdev vdev hdisk2 vadapter vhost0 dev client_disk1` ... vytvoří virtuální disk s názvem client_disk1  

#### Vytvoření virtuálních zařízení pro logické oddíly – VSCSI – disk z LV

`mkvg -f -vg vioserver1VG hdisk1 hdisk5` ... vytvoří VG vioserver1VG (konvence: VIOS_nameVG) z hdisk1 a hdisk5
`extendvg vioserver1VG hdisk2 hdisk6` ... rozšíří VG o hdisk2 a hdisk6
`mklv -lv LPAR1hd1LV vioserver1VG 30G hdisk0` ... vytvoří LV LPAR1hd1LV ve VG vioserver1VG na hdisk0 (konvence: LPAR_nameHD_nameLV)  
`mkvdev -vdev LPAR1hd1LV vadapter vhost0 [-dev vtLPAR1hd1]` ... vytvoří virtuální disk z LV LPAR1hd1LV [název zařízení vtLPAR1hd1]  

#### Vytvoření virtuálních zařízení pro logické oddíly – VSCSI – disk ze souboru

`mksp -f lparpool hdisk2` ... vytvoří storage pool „lparpool“  
`mksp -fb fbpool -sp lparpool -size 6G` ... vytvoří fb (file-backing) souborový storage pool  
`mkbdsp -sp fbpool 2G -bd File2 -vhost4 [-tn vtscsi1]` ... vytvoří soubor File2 v souborovém storage poolu fbpool pro adaptér vhost4 [s názvem zařízení vtscsi1]  

#### Mazání virtuálních zařízení

`rmvdev -vtd vtscsi1` ... smaže virtuální SCSI zařízení vtscsi1 (musí se předtím odebrat ze systému pomocí rmdev)  
`rmdev -dev vhost0` ... zruší definici virtuálního SCSI adaptéru vhost0  
`rmdev -dev vhost0 -recursive` ... smaže vhost0 včetně všech dceřiných zařízení  

#### Nastavování parametrů na klientovi (na LPARu)

`chdev -dev fscsi0 -attr fc_err_recov=fast_fail dyntrk=yes -perm` ... nastaví permanentní změnu (po vypnutí/zapnutí LPARu) pro dynamic tracking (paralelní zapisování na disk) a fast_failover
`chpath -l hdisk4 -p vscsi5 -a priority=2` ... na klientovi se nastaví priorita, s jakou se budou sdílet disky mezi VIO servery
`chdev -l hdisk5 -a hcheck_interval=20 -P` ... nastaví interval zdravotních kontrol
`lsattr -El hdisk5 | grep hcheck_interval` ... kontrola, zda je nastaven Health Check interval = 20
`lsattr -El ent0 | grep media_speed` ... kontrola, zda je nastavena rychlost na 1000_Full_Duplex
`lsattr -El fscsi5|grep fc_err_recov` ... kontrola, zda je nastaveno fast_fail
`lsattr -El fscsi5|grep dyntrk` ... kontrola, zda je nastaveno Dynamic Tracking FC Devices yes
`lspath -AHE -l hdiskx -p vscsi5` ... ukáže prioritu

#### Konvence

Název node (LPAR): názevSERVERU_budova_sériovéČÍSLO, například Vio1_b2_db4ef
`slot <20` ... eth karta  
`slot >20` ... hdisk, sudé na `vio1`, liché na `vio2`, první hdisk, potom swap  
`vioServerVG` ... název VG  
`[partitionName][hdX]LV` ... název LV (`saxsap15phd0LV`)

#### VIO disky pro HACMP

Na VIO serverech:
`chdev -dev hdisk1 -attr reserve_policy=no_reserve` ... disk nebude v reserved módu (použití Enhanced Concurrent Mode)
Na klientech:
`chdev -l hdisk1 -a hcheck_interval=20 -a hcheck_mode=nonactive -P` ... nastavení parametrů

#### Disky při 2 VIOS, nebo při 2 cestách

`chdev -dev fscsi0 -attr fc_err_recov=fast_fail dyntrk=yes -perm`  
`chdev -dev hdisk1 -attr reserve_policy=no_reserve`

#### SEA a EtherChannel

`mkvdev -sea ent0 -vadapter ent2 -default ent2 -defaultid 1 -attr ha_mode=auto ctl_chan=ent3 netaddr=9.3.4.1 largesend=1` ... nadefinuje SEA s failoverem, komunikační kanál přes ent3  
`chdev -dev ent4 -attr ha_mode=auto ctl_chan=ent3` ... nakonfiguruje již nakonfigurované SEA na failover mód s kontrolním kanálem přes ent3 pro virtuální kartu ent4  
`chdev -dev ent4 -attr ha_mode=standby` ... manuální failover  

#### [IVM](http://publib.boulder.ibm.com/infocenter/powersys/v3r1m5/topic/iphch/abstract_ivm.htm) ... Integrated Virtualization Manager

produkt – balík nástrojů na ovládání systému umístěného na Virtual I/O serveru

`mksysplan -f Server.sysplan -m Server-9117-MMA-SN123456` ... vytvoří [sysplan](http://publib.boulder.ibm.com/infocenter/powersys/v3r1m5/index.jsp?topic=/iphch/iphchkickoff.htm) – informace o Power spravovaném systému  

#### SEA s VLANy

`mkvdev -sea ent0 -vadapter ent1 -default ent1 -defaultid 199` ... vytvoří další virtuální síťový adaptér. Neoznačené pakety budou na VLANu 199  
`mkvdev -vlan ent2 -tagid 10` ... vytvoří další virtuální síťový adaptér na VLANu 10
