---
title: AIX - Správa systému, balíčky, uživatelé, ...
---

## Externí odkazy

[AIX 6.1](http://www.ibm.com/support/knowledgecenter/ssw_aix_61/com.ibm.aix.base/kc_welcome_61.htm) – oficiální stránka podpory  
[AIX komunita na DW](https://www.ibm.com/developerworks/community/wikis/home?lang=en#!/wiki/Power%20Systems/page/AIX)  
[Příkazy](http://l-gee.net/unix/table_aix.html)  
RPM balíčky: [AIX Toolbox](ftp://public.dhe.ibm.com/aix/freeSoftware/aixtoolbox/RPMS/ppc/)  
RPM balíčky: [AIX Toolbox for Linux Applications](http://www-03.ibm.com/systems/power/software/aix/linux/toolbox/rpmgroups.html)  
RPM balíčky: [Perzl.org](http://www.perzl.org/aix/)  
RPM balíčky: [oss4aix.org](http://www.oss4aix.org/download/everything/RPMS/)  

## Uživatelé

`aixpert -f mysec.xml` ... importuje bezpečnostní politiky ze souboru `mysec.xml`  
`chdev -l sys0 -a enhanced_RBAC='true'` ... po rebootu aktivace [RBAC](http://www.ibm.com/developerworks/aix/library/au-aix_rbac/index.html) (Role Based Authentication Control)  
`chdev -l sys0 -a max_logname=10` ... povolí loginy o max. délce 10 znaků  
`chuser unsuccessful_login_count=0 UZIVATEL` ... zastaví parametr pro uživatele `UZIVATEL`  
`lssec -f /etc/security/lastlog -s root -a unsuccessful_login_count` ... ukáže počet neúspěšných loginů roota  
`lsuser UZIVATEL` ... vypíše parametry uživatele `UZIVATEL`  
`lsuser -R LDAP -a id gecos ALL` ... vypíše všechny LDAP uživatele  
`lsgroup ALL` ... vypíše všechny skupiny a jejich parametry  
`mkuser AAA` ... vytvoří uživatele `AAA`  
`mkgroup adms=john,mary DELIVERY` ... vytvoří skupinu `DELIVERY`, kterou spravují admini `john` a `mary`  
`mkrole authorizations=aix.wpar.system newRole` ... vytvoří novou roli pro zapínaní/vypínání WPARů v RBAC. Musí se ještě aplikovat `setkst`  
`passwd UZIVATEL` ... provede změnu hesla pro uživatele `UZIVATEL`  
`pwdadm -c UZIVATEL` ... nastaví, že heslo pro uživatele `UZIVATEL` nevyprší  
`rmuser UZIVATEL` ... smaže uživatele `UZIVATEL`  
`echo "user:n3w_p466w0rd" | /bin/chpasswd -c` ... změní heslo z příkazového řádku, nekryptované heslo  
`echo $UNAME:$NEWHASH | /usr/bin/chpasswd -e` ... změna hesla z příkazového řádku, kryptované heslo v argumentu  
`chsec -f /etc/security/user -s default -a logintimes=:0800-1700` ... změní v `/etc/security/user` pro všechny uživatele hodnotu `logintimes` (mohou se připojovat mezi 8:00 až 17:00)  
`chsec -f /etc/security/lastlog -a unsuccessful_login_count=0 -s USER` ... vynuluje neúspěšné pokusy o přihlášení pro uživatele  
`setkst -t role chuser roles=newRole default_roles=newRole user1` ... přiřadí se uživateli `user1` role `newRole` a aplikuje se v kernel security tables  
`usrck` ... zkontroluje definice uživatelů v `/etc/passwd`  
`/etc/security/mkuser.default` ... definice nově vytvořených uživatelů  
`/etc/security/limits`  
`/etc/nologin` ... pokud existuje tento soubor, uživatelé se nemohou připojit  

## Balíčky

`/usr/sbin/emgr -P` ... zobrazí zamknuté balíčky  
`emgr -r -L DbgKernel` ... odebere vnitřní úpravu jádra, která se jmenuje `DbgKernel`  
`/var/adm/ras/emgr.log` ... emgr logy  
`epkg` ... vytváření EFIXů – interim fixů, tedy záplat, které ještě nejsou součástí SP  
`emgr -l` ... souhrn nainstalovaných záplat  
`inutoc .` ... vytvoří indexový soubor `.toc` s popisy balíčků a závislostmi  
`instfix -ic` ... seznam všech fixů, které jsou pokryty nainstalovanou verzí  
`instfix -ik IZ05535` ... ukáže, zda fix byl nainstalován  
`instfix -icqv | grep ':-:'` ... ukáže, které filesety chybí aktuální verzi AIXu nainstalované na systému  
`installp` ... instalace balíčků  
`installp -a -d. gskta.rte` ... nainstaluje balíček `gskta.rte`  
`installp -a -d . *` ... nainstalují se všechny balíčky v tomto adresáři  
`installp -u` ... odinstalace balíčků  
`geninstall -I "a -cgNQqwX -J" -Z -d .` ... instalace balíčků  
`geninstall -I "a -cgNqwX -J" -Z -d . -f File` ... instalace rte  
`geninstall -d . robi.rte` ... instalace balíčku z aktuálního adresáře  
`lppchk -v` ... zkontroluje konzistenci nainstalovaných balíčků  
`lppchk -l` ... zkontroluje symbolické linky balíčků  
`lslpp -l bos.rte.*` ... vypíše seznam všech balíčků, které začínají na `bos.rte.`  
`lslpp -h` ... vypíše data, kdy se nainstalovaly (patchovaly) jednotlivé balíčky  
`lslpp -w /usr/bin/lssec` ... ukáže, do kterého balíčku patří `/usr/bin/lssec`  
`lslpp -f bos.rte.security` ... seznam všech souborů balíčku `bos.rte.security`  
`mkinstallp -d /tmp/pkg` ... interaktivní vytváření bff balíčků  
[`mklpp`](http://ramses.smeyers.be/varia/aix/createlpp/) ... vytváření lpp balíčků  
`smitty install_all`  
`smitty bffcreate` ... vytvoří bff balíčky z instalačních médií  
`updateios -commit` ... upgrade (VIO serveru?)  
`updateios -install -accept -dev 'FixPack11.1 path'`  
`ioslevel`  
`http://www-933.ibm.com/support/fixcentral/main/System+p/AIX` ... fixy a nové TL a ML  

### Zařízení

`bindprocessor -q` ... ukáže virtuální procesory  
`bootinfo -r` ... výpis velikosti paměti  
`bootinfo -K` ... počet bitů (32/64) architektury  
`bootinfo -s hdisk0` ... velikost disku `hdisk0`  
`chattr` ... mění parametry ovladačů  
`chdev -dev hdisk1 -attr reserve_policy=no_reserve` ... nastaví zařízení `hdisk1`, že jde použít na více než jednom VIO  
`cfgmgr (-v)` ... detekuje nová zařízení (upovídaný výpis)  
`cfgmgr -v -l scsi0 -v` ... detekuje a nastaví nová zařízení `scsi0` a jeho děti, upovídaný výpis  
`cfgmgr -vl ssar` ... detekuje a nastaví SSA zařízení  
`cfgmgr -i lpp_source` ... nainstaluje filesety s ovladači k zařízením, která nemají ovladač  
`drslot` ... (Dynamically reconfigure slot) spravuje a dynamicky mění sloty (například hot-plug vkládání PCI karet do slotů)  
`getconf` ... informace o nastavení systému (kernel atd.)  
`lparstat -i` ... informace o LPARu  
`lsattr -El fscsi6` ... vypíše nastavení zařízení `fscsi6`  
`lsattr -E -l sys0 -a realmem|systemid` ... výpis velikosti paměti|S/N  
`lsattr -El en0` ... parametry driveru  
`lsattr -El ent0` ... parametry hardwaru  
`lscfg` ... seznam nastavených zařízení a jejich fyzická adresa v počítači (Unit.Model.S/N-lokace-slot)  
`lscfg -vpl hdisk1|proc0|mem0` ... výpis informací o disku `hdisk1` (výrobce, typ, ...)  
`lsdev -Cc (h)disk|adapter|if|tape` ... seznam daného druhu zařízení včetně fyzické lokace a typu  
`lsdev -Cs vscsi|scsi|pci` ... (= `lsparent -Ck scsi`) seznam zařízení třídy `scsi`  
`lsdev -l hdisk2 -H` ... vypíše zařízení `hdisk2` a hlavičky atributů  
`lsdev -p fscsi6` ... vypíše všechny děti zařízení `fscsi6`  
`lsdev -Cl hdisk2 -F parent` ... ukáže rodičovské zařízení pro `hdisk2`  
`lsdev -P -c tape -F "type subclass description"` ... jaké všechny páskové mechaniky jsou podporovány  
`lsdevfc` ... vypíše fibre channel zařízení  
`lsdisp` ... ukáže nainstalované grafické adaptéry  
`lsparent -C -l hdisk9` ... ukáže rodičovské zařízení pro `hdisk9`  
`lsrsrc "IBM.ManagementServer"` ... ukáže HMC server, pokud je  
`lsslot -c pci` ... informace o PCI slotech (zařízení, lokace)  
`lsslot -c slot` ... výpis zařízení a jejich slotů  
`lssyscfg -m Server-9117-570-SN65B2E80 -r lpar -F name` ... ukáže jména virtuálních podstrojů (LPARů)  
`lsvpd` ... ukáže Vital Product Data (SN, typ, model atd.) systému  
`lvlstmajor` ... seznam major čísel k zařízením  
`mkdev` ... vytváření zařízení v ODM  
`mkdev -c disk -s scsi -t type -p scsi1 -w whereconnected -a pv=yes` ... vytvoří zařízení SCSI disk na řadiči `scsi1` s parametrem PV  
`mkdev -d -c disk -s scsi -t osdisk -p scsi0 -w x,0` ... nastaví zařízení „jiný systémový SCSI disk“ do stavu „defined“  
`mkdev -l hdisk2` ... nastaví zařízení podle předdefinovaných parametrů v `PdDv`  
`mkvdev -vdev <hdisk> -vadapter <vhost> -dev <vtd>` ... vytvoří virtuální zařízení (hdisk na adaptéru vhost bude mít jméno vtd)  
`chdev -dev <hdisk> -attr pv=yes` ... vytvoří PVID pro hdisk  
`oslevel -s` ... ukáže verzi, ML a TL AIXu  
`oslevel -rl 5300-06` ... ukáže, které balíčky chybí do TL 06  
`prtconf` ... souhrnné informace o systému, HW atd.  
`rmdev -l en1 -d` ... vymaže ovladač síťové karty  
`rmdev -l ent1 -d` ... vymaže informace o HW síťové karty  
`rmdev -l pci2 -R` ... rekurzivní odstranění zařízení  
`rmss -c 512` ... emuluje 512 MB paměti  
`rmss -r` ... vypne emulaci paměti  
`schedo -a` ... vypíše parametry procesoru  
`schedo -o vpm_xvcpus=-1` ... vypne dynamické měnění počtu virtuálních procesorů (VP Folding)  
`schedo -o smt_snooze_delay` ... ukáže parametr SMT snoozing (lze zjistit i `lsattr -El proc0`)  
`smtctl` ... zobrazí/změní stav SMT (Simultaneous multi-threading). Pro parametr `boot` se musí udělat `bosboot -a`  
`uname -a` ... ID počítače + OS  
`/usr/lpp/EMC/CLARiiON/bin/inq.aix32_51 -clar_wwn` ... informace o storage a lunech na Clarionu  

### [Firmware a ovladače](http://www.ibm.com/developerworks/wikis/display/WikiPtype/p5+System+Firmware+Upgrade)

<http://www-933.ibm.com/support/fixcentral/firmware/supportedCombinations> na podporovaný firmware u jednotlivých strojů  
`lsmcode -c` ... ukáže firmware  
`lsmcode -rd ent0` ... ukáže firmware síťové karty  
`lsmcode -A` ... ukáže všechny firmwary  
`/usr/lpp/diagnostics/bin/update_flash -v -f 01SF240_382_382` ... otestuje firmware, zda je OK  
`/usr/lpp/diagnostics/bin/update_flash -f 01SF240_382_382` ... aplikuje firmware  
`/usr/lpp/diagnostics/bin/update_flash -r` ... Reject firmware – přehraje temporary FW tím, co je v permanent FW  
`ldfware -file 01EA3xx_yyy_zzz` ... update na VIO  
`invscout` ... oskenuje všechna zařízení a vypíše jejich firmware (včetně systémového firmwaru Power stroje)  
[ftp://ftp.software.ibm.com/software/server/firmware/catalog.mic](ftp://ftp.software.ibm.com/software/server/firmware/catalog.mic) ... nejnovější databáze ovladačů pro invscout  
`/var/adm/invscout/microcode/catalog.mic` ... lokace katalogu ovladačů (firmware, microcode)  
[https://www-304.ibm.com/webapp/set2/mds/mds](https://www-304.ibm.com/webapp/set2/mds/mds ) ... místo na upload výstupu invscout (*.mup) – analyzuje výstup, doporučí upgrade, dodá linky i postup  

## Jádro

`/etc/tunables/nextboot` ... nastavení parametrů jádra pro další reboot  
`tuncheck -r -f nextboot` ... zkontroluje parametry jádra v `/etc/tunables/nextboot` pro další reboot  
`smit load64bit` ... zapne podporu 64bitových aplikací na 32bitovém jádře  
`/etc/tunables/lastboot` ... parametry jádra po posledním (současném) startu OS  
`ln -sf /usr/lib/boot/unix_64 /unix; ln -sf /usr/lib/boot/unix_64 /usr/lib/boot/unix; bosboot -ad ipldevice; shutdown -Fr` ... změna jádra na 64bit  

## Procesy a výkon serveru

`/usr/lpp/perfagent/daily.cf` ... konfigurační soubor pro `xmwlm`  
`cat /proc/sys/fs/jfs2/memory_usage` ... využití bufferů (cache) file systému – části paměti pro čtení diskových operací dopředu  
`dbx -a PID` ... debuguje program (ukáže vlákna atd.)  
`dbx /usr/java/bin/java core` ... debuguje core soubor  
[`dbx`](https://blogs.oracle.com/mandalika/entry/sun_studio_debugging_multi_threaded) ... příkazy: `th` – výpis vláken, `th info` – info o vláknech, `detach` – vyskočí a neukončí proces, `exit` – vyskočí, ukončí proces, `registers` – ?, `th 3` – info o vláknu 3, `thread current nb` – ?, `cont` – pokračuje ve vykonávání programu, `what` – vypíše, jaké instrukce se zrovna vykonávají  
`ipcs -am` ... ukazuje meziprocesovou komunikaci (InterProcess Communication)  
`ipcrm -m ID` ... zruší meziprocesorovou komunikaci `ID`  
`lvmstat -v rootvg -e` ... povolí statistiky `rootvg`  
`lvmstat -v rootvg 2 6` ... ukáže šest statistik po 2 sekundách  
`lvmstat -l datalv -d` ... zakáže statistiky `datalv`  
[`perf53`](ftp://service.boulder.ibm.com/aix/tools/perftools/perfpmr/perf53/) ... nástroj na posbírání dat o výkonnosti AIX 5.3  
`procsig 111` ... ukáže signály pro `kill` pro daný proces  
`proctree PID` ... strom rodičovských procesů pro proces `PID`  
`procwait` ... počká na konec procesu a ukáže status  
`ps -fT 1111` ... ukáže stromovou strukturu procesu 1111 a podprocesů  
`ps eww $PID` ... ukáže proměnné prostředí pro proces `$PID`  
`topasrec` ... zaznamenává data topasu  
`sa1` ... démon umožňující chod `sar`  
`sar -u` ... report reporty do `/var/adm/sa/sa07`  
`svmon -Put 5` ... ukáže informace o 5 procesech nejvíce využívajících paměť  
`svmon -U -t 10 -O summary=basic` ... ukáže stručný výpis 10 uživatelů, kteří využívají nejvíce paměti  
`topas` ... ukazuje momentální vytíženost systému  
`topasout` ... čte výstup souboru `xmwlm` nebo `topasrec`  
`tprof -skex sleep 4` ... provede analýzu během trvání příkazu `sleep` – knihovny, spotřeba CPU  
`truss COMMAND` ... trasuje příkaz `COMMAND`  
`vmstat` ... informace o paměti, CPU, paging space atd.  
[`wlmcntrl`](http://wiki.lodbrok.be/?n=WikiAIX.WikiAIXNote) ... AIX Workload Manager  
`wlmmon` ... zpracovává zápisy `xmwlm`  
`xmwlm` ... zapisuje některé výkonnostní veličiny v průběhu času, jako využití paměti, CPU, disku, zapisuje do `/etc/perf/daily`. Soubory lze číst `topasout`  
`/etc/.init.state` ... ukáže aktuální run level  
**WLM** – WorkLoad Manager – kontroluje výkon systému, umí omezovat prostředky pro jednotlivé aplikace. WSM je webová konfigurace WLM  
`lswlmconf` ... ukáže všechny nadefinované profily WorkLoad Manageru  
`lswlmconf -c` ... ukáže současnou konfiguraci  
`confsetcntrl -C confset1 standard` ... zkopíruje konfiguraci `standard` na `confset1`  
`wlmcntrl -a` ... odstartuje [WLM](http://www.redbooks.ibm.com/abstracts/sg245977.html) v aktivním módu  
`wlmcntrl -p` ... odstartuje WLM v pasivním módu  
`wlmcntrl -o` ... zastaví WLM  
`wlmstat 2 3` ... 3 výpisy statistiky WLM po 2 sekundách  
`smitty wlmconfig` ... nastavení WLM  
`smitty wlmclass_gal` ... nastavení tříd WLM  
`/etc/wlm/Config/limits`, `/etc/wlm/Config/shares` ... konfigurační soubory  
`wlmcheck -d Config` ... ukáže třídy v profilu „Config“  
`lsclass -C System` ... ukáže třídu `System`  
[`lpar2rrd`](http://www.lpar2rrd.com/) ... webový nástroj na zobrazení výkonnosti, paměti a konfigurace LPARů  

## Informace o discích, LVM, FS, PS, dump

`bootinfo -s hdisk0` ... velikost disku `hdisk0`  
`lsdev -Cc adapter` ... seznam řadičů  
`lsdev -Cc disk` ... seznam disků  
`lsdev -p hdisk0` ... který adaptér ovládá disk `hdisk0`  
`lsparent -Pl scsi0` ... které disky ovládá řadič scsi0  
`lscfg | grep disk` ... názvy disků  
`lscfg -vl hdisk0` ... podrobné informace o disku `hdisk0`  
`lsattr -El hdisk0` ... nastavení driveru disku `hdisk0`  
`lspath` ... který řadič ovládá který disk  
`fget_config -vA` ... informace o discích v diskových polích  
`datapath query adapter` ... seznam řadičů pro Fibre Channel  
`datapath query device` ... seznam zařízení pro FC  
`datapath query essmap|grep hdisk1667` ... informace o disku ve Fibre Channel  
`lsvp -a` ... výpis jednotlivých cest a harddisků ve Fibre Channel  
`lsvp -d` ... seznam pozic v jednotlivých bay ve Fibre Channel  
`lsvpcfg` ... seznam nastavení virtual path, přiřazení VG atd.  
`fcstat fscsi0` ... stav a statistiky řadiče pro Fibre Channel `fscsi0`  
`lsdev -C -t hdisk -c disk -s ssar -H` ... ukáže SSA disky  
`ssaxlate -l hdisk5` ... info o SSA disku `hdisk5`  
`lspv`  
`lsvg`  
`lsps`  
`lsfs`  
`bootlist -m normal -o` ... ukáže pořadí bootování  
`lsps -a` ... ukáže paging space  
`sysdumpdev -l` ... ukáže aktivní sysdump disky  
`sysdumpdev -e` ... ukáže potřebné místo na system dump  
`kdb` ... analýza sysdumpu nebo kernelu  

## ODM

`odmadd parts.add` ... přidá položky v `parts.add` do ODM (ODM soubor `parts` je definován v souboru)  
`synclvodm` ... synchronizuje LVM a ODM informace  
`odmcreate parts.cre`  
`odmchange -qpart_description=Wheel -oparts parts.change` ... přepíše záznamy s popisem `Wheel` v ODM databázi `parts` informacemi ze souboru  
`odmdelete -qpart_description=Wheel -oparts` ... smaže položku obsahující `Wheel` z ODM databáze `parts`  
`odmdrop -o parts` ... zruší celou ODM tabulku `parts`  
`odmget -q "name=hdisk0 and attribute=pvid" CuAt` ... vypíše z ODM databáze `CuAt` záznamy, kde `name=hdisk0` a `attribute=pvid`  
`odmget -q name=hdisk3 CuDv | grep parent` ... ukáže rodičovské zařízení pro `hdisk3`  
`odmget -q parent=lhea0 CuDv | grep name` ... ukáže všechna dětská zařízení síťového hubu HEA (Host Ethernet Adapter)  
`odmget -q attribute=TCB_STATE PdAt` ... zjistí, zda je zapnuté TCB (Trusted Computing Base) (příkaz `tcbck`)  
`odmshow CuAt` ... ukáže datovou strukturu (definice proměnných) ODM registru `CuAt`  
`/etc/objrepos/CuAt` ... CustomizedAttributes  
`$ODMDIR/CuDv` ... CustomizedDevices – zařízení, LVM atd.  
`CuDep` ... CustomizedDependencies – informace o LVM atd.  
`CuDvDr` ... CustomizedDevicesDrivers – minor/major čísla atd.  
`PdDv` ... PredefinedDevices – předdefinované parametry k zařízením  
`PdDvLn`  

## Služby

`lssrc -a` ... seznam a stav všech služeb  
`lssrc -s tlmagent` ... ukáže stav služby `tlmagent`  
`lssrc -g tcpip` ... stav všech služeb ve skupině `tcpip`  
`refresh -s syslog` ... restartuje službu `syslog`  
`stopsrc -s inetd` ... zastaví službu `inetd`  
`startsrc -s inetd` ... spustí službu `inetd`  

## Chybová hlášení, log soubory

`alog -ot boot` ... ?  
`audit on` ... zapne auditování ([popis auditu na IBM support](http://www-01.ibm.com/support/docview.wss?uid=isg3T1000212))  
`audit off` ... vypne auditování  
`audit query` ... stav auditování  
`/etc/security/audit/` ... konfigurace  
`cat /var/log/eprise/aaa | auditpr -v` ... naformátuje audit log na čtení (zobrazí audit)  
`/var/adm/res/conslog` ... log po rebootu – konzola  
`chcore -c on -p on -n on -l /corefiles` ... nastaví, aby se dump soubory ukládaly do `/corefiles`, byly komprimovány a ve jménu byl PID a čas pádu aplikace  
`lquerypv -h <core file> 64c` ... ukáže, která aplikace dump vyvolala  
`errpt` ... (error report) seznam všech chybových hlášení  
`errpt -aj XXXXX` ... podrobný popis chybového hlášení `XXXXX`  
`/usr/lib/errdemon` ... démon pro `errpt`  
`/usr/lib/errdemon -l` ... ukáže statistiky logu `errpt`  
`file /core` ... napíše informaci o core souboru  
`more /var/sna/sna.err` ... chybová hlášení  
`errclear -d S 1` ... smaže všechny „S“oftwarové chyby starší 1 dne  
`errclear 0` ... smaže všechny chyby z logu  
`errlogger "To je test"` ... vytvoří chybové hlášení s popisem „To je test“  
`/usr/lib/errdemon -l` ... informace o stavu hlásiče chybových hlášení  
`diag -a` ... update nastavení systému  
`diag -d sysplanar0 -c -L complete` ... zapíše Repair Action do `errpt`  
`snap -r`  
`snap -a`  
`snap -gbc`  
`snap -D` ... získá `/unix` a dump soubor  
`snapcore /home/root/core` ... získá data z core souboru a zabalí je do PAX souboru vhodného pro analyzování SW chyby. Výsledek v `/tmp/snapcore`  
`svmon` ... analyzování (nebo získání) obrazu virtuální paměti  
`svmon -G` ... ukáže statistiku virtuální a normální paměti  
`/usr/lpp/diagnostics/bin/diagrpt -a` ... diagnostická zpráva o každém zařízení  
`http://www.ahinc.com/aix/led.htm` ... LED kódy zobrazující se na displeji chyb na bedně počítače  

`lsitab -a` ... ukáže procesy, které se spouštějí při startu systému  
`chitab` ... mění `inittab`  
`rmitab` ... bere věci z `inittabu`  
`mkitab` ... přidává do `inittabu`  
`acctcom` ... ukáže historii procesů (čerpá z `/var/adm/pacct`)  
`fwtmp < /var/adm/wtmp > /tmp/wtmp.txt` ... manipulace se souborem `wtmp` – konverze z wtmp formátu do textu  
`/usr/sbin/acct/fwtmp -ic < /tmp/fwtmp.txt > /var/adm/wtmp` ... konverze z TXT do wtmp formátu  
`trcrpt/trcstop/trace` ... sleduje jádro a dělá zápisy do log souboru  

### Accounting

`/usr/lib/acct/turnacct on/off` ... zapne/vypne accounting  
`/usr/sbin/acct/ckpacct 10000` ... vypne accounting, nechá jen `pacct` omezené velikosti a zbytek přesune do `pacct1`, poté spustí accounting  
`/usr/sbin/acct/acctcom pacct1` ... ukáže záznamy (procesy) v `pacct1`  

## Ostatní

`banner` ... velké nápisy  
`swcons` ... přesměruje výstup konzoly jinam  
`pg` ... jako `more`  
`uux` ... spustí na jiném unixu  
`wall` ... zpráva pro ostatní přihlášené uživatele  
`timex` ... ukáže aktivitu systému během příkazu  
`odmget -q attribute=TCB_STATE PdAt` ... zjistí, zda je zapnutý TCB – Trusted Computing Base bezpečnostní systém  
`telinit m = shutdown -m` ... přepne OS do Single-user = Maintenance módu  
`telinit q` ... nastartuje nové věci v inittabu v aktuálním RC  

## Terminál

`tty` ... vypíše zařízení aktuálního terminálu  
``echo "ahoj" > `tty` `` ... vypíše „ahoj“ na aktuální terminál  
`stty -a` ... ukáže nastavení kláves terminálu  
`stty -echo` ... nastaví aktuální terminál tak, že nejsou vidět znaky, které jdou z klávesnice  
