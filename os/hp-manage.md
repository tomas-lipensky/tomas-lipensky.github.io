---
title: HP-UX - Správa systému
---

## Administrace

`/usr/sbin/sam` ... (System Administration Manager) konfigurační nástroj na všechno, textový, pokud je `$DISPLAY`, tak i grafický  
`sam -r` ... restricted SAM – omezený pro jiné uživatele než root  
`/var/sam/log/samlog` ... log soubor  
`/usr/sbin/smh` ... System Management Homepage – (SysMgmtWeb)  
`smh -r` ... restricted smh – omezený smh  
`smhstartconfig` ... ukáže nastavení startu nástroje smh  
`smhstartconfig -a on -b off` ... zapnutí smh autostart, URL: `http://localhost:2301`  
`smhstartconfig -a off -b on` ... zapnutí smh start on boot, URL: `https://localhost:2381`  
`/etc/init.d/hpsmh` ... nastavení autostartu a start on boot  
`swlist -l product | grep -i wbem` ... ukáže doplňky pro smh  
`lanadmin -x card_info PPA` ... ukáže firmware, drivery, ...  

## Hardware

`cstm` ... info o hardwaru (`map` – výpis hardwaru, `sel 1` – výběr, `info` – získání info, `il` – výpis, `exit`)  
`diskinfo` ... info o disku  
`diskinfo /dev/rdisk/disk3` ... informace o disku `/dev/rdisk/disk3`  
`dmesg | grep Physical` (`grep Physical /var/adm/syslog/syslog.log`) ... velikost paměti  
`/var/PSS/tools/getsn` ... sériové číslo serveru  
`/usr/contrib/bin/machinfo` ... informace o procesoru, paměti a OS  
`print_manifest` ... vypíše informace o počítači – typ počítače, sériové číslo, zařízení, ...  
`echo itick_per_tick/D | adb -k /stand/vmunix /dev/kmem | tail -1 | awk '{print $2/10000}'` ... rychlost CPU  
`ioscan -fnk` ... seznam všeho HW (I/O zařízení), všechny informace, cachované informace  
`ioscan -fn` ... informace o HW (full info + name dev)  
`ioscan -fC disk` ... seznam disků s úplnými informacemi  
`ioscan -N` ... HW cesta v novém Agile View formátu `X/X/X/X/X.WW Port Name.LUN Address`  
`ioscan -m lun /dev/rdisk/disk30` ... ukáže všechny cesty k `disk30`  
`ioscan -m dsf /dev/disk30` ... ukáže starý Legacy DSF a nový Persistent DSF (Device Special File) k zařízení `disk30`  
`ioscan -m hwpath`  
`ioscan -e` ... ukazuje EFI (Extensible Firmware Interface) cestu (bios) k zařízením  
`ioscan -P health` ... ukáže zdraví jednotlivých cest k diskům  
`ioscan -C cell (lan, disk, fc, ext_bus, processor, tty)` ... seznam HW objektů typu základní deska (síťová karta, disk, Fibre Channel, karta, ...)  
`ioscan -funC disk` ... detailní informace o discych  
`ioscan -fn /dev/dsk/c0t6d0s2` ... info o zařízení `/dev/dsk/c0t6d0s2`  
`ioscan -fH 0/0/0/1/0` ... úplný výpis o zařízení na 1. desce/1. SBA/1. LBA/2. zařízení/1. funkce  
`ioscan -fn | grep NO` ... seznam zařízení, co nepracují korektně  
`model` ... informace o modelu serveru  
`/usr/sbin/olrad` ... (11v3) manipulace s `OL*` zařízeními  
`olrad -q` ... (11v3) ukáže reálnou HW cestu k [OL*](http://docs.hp.com/en/5992-1908/5992-1908.pdf) (On-line Add and Replace) kartám  
`olrad -a 0-0-1-3` ... pokyn ke vložení karty do zvoleného slotu (vypne napájení slotu)  
`pdweb` ... analyzuje zvolené sloty a zjistí, zda je bezpečné vyměnit `OL*` zařízení  
`rad` ... (11v1, 11v2) manipulace s `OL*` zařízeními  
`rad -q` ... (11v1, 11v2) ukáže reálnou HW cestu k [OL*](http://docs.hp.com/en/5992-1908/5992-1908.pdf) (On-line Add and Replace) kartám  
`scsimgr get_attr -a wwid /dev/disk/disk1` ... (11v3) ukáže WWID disku ve Storage  
`scsimgr get_attr -a lunid /H 64000/0xfa00/0x4` ... (11v3) ukáže LUN Id disku ve Storage  
`scsimgr -f disable -H 1/0/2/1/0.0x50001fe15003112c.0x4001000000000000` ... zakáže zadanou cestu k disku  
`scsimgr -f enable -H 1/0/2/1/0.0x50001fe15003112c.0x4001000000000000` ... povolí zadanou cestu k disku  

## Výkon a sledování systému

`top` ... využití paměti, CPU, procesů, ...  
`sar` ... využití CPU, paměti, disku, ...  
`sar 1 2` ... jeden test po 2 sekundách  
`iostat 1 2` ... jeden test I/O po 2 sekundách  
`ipcs` ... monitorování InterProcess Communication  
`/var/adm/syslog/syslog.log`  
`dmesg` ... výpis událostí jádra  

## Jádro a ovladače

`vi /etc/rc.config.d/nddconf`  
`/var/adm/kc.log` ... logy všech změn na jádře (všechny `kc*` příkazy)  

**HPUX >= 11i v2**  
`kconfig` ... manipulace s vmunix jádrem, bez parametru ukáže všechna nakonfigurovaná jádra  
`kconfig -av OldConfig` ... ukáže podrobné parametry o nakonfigurovaném jádře `/stand/OldConfig/vmunix`  
`kconfig -s OldConfig` ... zkopíruje současnou konfiguraci jádra do `OldConfig`  
`kconfig -l NewConfig` ... zkopíruje `NewConfig` do současné konfigurace jádra a provede všechny změny (parametry, moduly, ...)  
`kconfig -e OldConfig /tmp/OldConfig` ... exportuje nastavení `OldConfig` do souboru  
`kconfig -i OldConfig /tmp/OldConfig` ... importuje nastavení ze souboru do `OldConfig`  
`kconfig -D` ... ukáže změny, které nastanou po restartu  
`kcpath` ... nalezení současného jádra  
`kcmodule` ... spouštění/stopování a linkování modulů k jádru. Bez parametru vypíše seznam a stav všech modulů  
`kcmodule -v cdfs` ... podrobné informace o `cdfs`, jestli je dynamický, statický atd.  
`kcmodule -D` ... ukáže, jaké budou změny po rebootu  
`kcmodule cdfs=auto` ... `cdfs` se automaticky načte, když je potřeba  
`kcmodule -c NewConfig cdfs=unused` ... `cdfs` se zakáže v konfiguraci `NewConfig`  
`kctune` ... (11i v2, v3) nastavení jednotlivých přepínačů jádra a modulů – prohlížení/měnění parametrů  
`kctune -v nswapdev` ... ukáže popis parametru `nswapdev`, jeho přípustné a aktuální hodnoty a zda je dynamický  
`kctune -c NewConfig nswapdev=64` ... změní parametr `nswapdev` v konfiguraci `NewConfig`  
`kctune -C "Oracle cannot fork" maxuproc+=32` ... zvětší limit maxima procesů pro jednoho uživatele o 32 a přidá komentář do logu  
`kctune -D` ... ukáže, které změny parametrů se projeví po restartu  
`tuneserver -l` ... (`swlist Tune-N-Tools`) ukáže, jaké parametry jsou doporučené pro Oracle atd.  
`/opt/tuneserver/bin/tuneserver -o` ... provede změny parametrů na optimalizované, log v `/var/opt/tuneserver/logs/update.log`  
`/opt/tuneserver/bin/tuneserver -r` ... vrátí změny parametrů z optimalizovaných, log v `/var/opt/tuneserver/logs/restore.log`  
`kcusage` ... monitorování a statistika využití parametrů jádra  
`kcusage -t -h maxfiles_lim` ... ukáže statistiku za hodinu k parametru `maxfiles_lim` a ukáže 5 procesů, které to využívají nejvíce – démon `krm`  
`kcalarm` ... upozornění na překročení kvót u jednotlivých parametrů jádra  
`kclog` ... prohlížení logů `kc*` příkazů (filtrování `/var/adm/kc.log`)  
`kclog 5` ... 5 posledních událostí  
`kclog -t tunable 6` ... 6 posledních změn s parametry jádra  
`kcweb` ... nastavení ovladačů jádra pomocí grafického webového rozhraní  

**HPUX <= 11i v1**  
`/stand/vmunix` ... jádro  
`/stand/dlkm` ... zkompilované moduly  
`/stand/system` ... txt soubor s konfigurací  
`sam` ... nastavování parametrů a modulů, vytvoří `/stand/build/*`  
`kmupdate /stand/build/vmunix_test` ... přehraje `vmunix`, `dlkm` atd. nově zkonfigurovaným v SAMu  

## Paměť a swap

`swapinfo` ... zobrazí velikost swapu  
`vmstat` ... statistika virtuální paměti  

## Crash systému

`/var/adm/crash` ... crash dump  
`crashconf` ... konfigurace crashdump  
`crashconf -v` ... vypočítá místo pro crashdump  
`savecrash` ... uloží crash dump obraz  
`crashutil` ... kopírování crash dump a práce s crashdumpem  

### Speciální zařízení - [DSF](dsf.html)

`insf` ... (install special files) vytvoří `/dev/xxx` soubory pro všechna nová zařízení (která byla vložena od posledního rebootu)  
`insf -v -e -H 64000/0xfa00/0x0` ... znovu vytvoří (`-e`) DSF pro disk v parametru `-H` a ukáže výsledek (`-v`)  
`insf -v -e -C estape` ... znovu vytvoří všechny DSF pro třídu `estape`  
`insf -v -L` ... vytvoří stará Legacy DSF (`c11t0s1s2` místo `disk2_p2` atd.)  
`mksf` ... (make special file) vytvoří `/dev/` soubor se zadanými parametry  
`mksf -v -H 64000/0xfa00/00 -b DDS2 -w -n` ... vytvoří DSF pro pásku se speciálními parametry (DDS2)  
`mknod` ... vytvoří `/dev/` soubor podle major/minor čísla  
`mknod /dev/vg01/group c 64 0x010000` ... vytvoří DSF podle major/minor čísla, většinou LVM objekty  
`rmsf` ... (remove special file)  
`rmsf -v -x` ... vymaže DSF spojená se "stale" zařízeními  
`rmsf -v -a /dev/disk1` ... vymaže všechna DSF spojená se zařízením `disk1`  
`rmsf -v -L` ... vymaže stará Legacy DSF (`/dev/rac/`, `/dev/dsk/`, `/dev/rdsk/`, `/dev/rac/`)  
`lssf` ... (list special files) seznam `/dev/` souborů a jejich ovladačů  
`lssf -s` ... vylistuje všechna DSF spojená se zařízením ve stavu "stale"  
`lssf /dev/rtape/tape0_BESTn` ... informace o pásce 20 (character-raw DSF) a jejích parametrech a driveru  
`lsdev` ... seznam zařízení, major/minor čísla a ovladače jádra  
`ls -l /dev/rchgr` ... seznam `/dev/rchgr` souborů (raw changer) a jejich major, minor čísel  
`ioscan /dev/dsk/c11t0d1s1` ... parametry a HW cesta disku na sběrnici c. 11, disk c. 0, lun c. 1, partition 1  
`echo Hello > /dev/tty0p0` ... pošle Hello na první konzoli  

### Uživatelé

[`/etc/default/security`](http://docs.hp.com/en/B2355-90696/security.4.html) ... definice pro uživatele  
`ls -l /tcb` ... zjistí, zda systém jede v TCB (Trusted)  
`listusers` ... seznam uživatelů  
`getprpw` ... (display protected password database) ukazuje expiraci hesla atd.  
`getprpw -l aaa` ... informace o uživateli `aaa` v TCB  
`/usr/lbin/modprpw -k aaa` ... (modify protected password database) odemkne/odexpiruje heslo uživatele `aaa` (`-e` zamkne)  
[`modprpw`](http://docs.hp.com/en/B2355-90691/modprpw.1M.html) `-m [parameter]=[value] [user]` ... modifikace parametrů v TCB  
`nsquery group root` ... ukáže, kteří uživatelé patří do skupiny `root`  
`passwd -f user` ... vyexpiruje uživateli `user` heslo a donutí jej změnit  
`passwd -x [days] [user]` ... nastaví maximální stáří hesla  
`useradd -u 12345 -g 54321 -m lipeto` ... vytvoří účet `lipeto` s uid 12345, gid 54321 a vytvoří domůvský adresář  
`usermod` ... modifikace uživatelů mimo TCB  
`userdel` ... mazání uživatelů  

### Balíčky

`/var/adm/sw/update-ux.log` ... logy práce s balíčky  
`/var/adm/sw/swinstall.log` ... log z instalace balíčků  
`/var/spool/sw` ... standardní [depot](http://www.hp.com/go/softwaredepot) zdroj balíčků  
`/var/adm/sw/products` ... IPD (Installed Product Database) soubor s informacemi o nainstalovaných balíčcích  
`securityreport.lge.fr.ibm.com`  
`swacl` ... show or change access control data  
`swconfig -x reconfigure=true SysMgmtHomepage.*` ... znovu nakonfiguruje balíčky `SysMgmtHomepage.*`  
`swcopy` ... kopíruje balíčky mezi jednotlivými instalačními zdroji (např. na síťový balíčkový server)  
`swinstall -s /depot PHSS_NNNNN` ... instalace balíčku `PHSS_NNNNN`  
`swinstall -s swserver:/depot -x autoreboot=true Update-UX` ... update ze síťového serveru  
`swlist` ... (software list) seznam nainstalovaných programů  
`swlist -l product | grep LVM` ... hledání nainstalovaného balíčku  
`swlist -l bundle QPKBASE` ... ukáže verzi HP-UX  
`swlist -l fileset @ server2` ... ukáže nainstalované filesety na serveru `server2`  
`swlist -d @ swserver:/depot` ... ukáže bundly, které jsou na `swserver` ve zdroji `/depot`  
`swlist -l patch | grep patchname` ... hledání nainstalovaného patche  
`swpackage` ... vytváří nové balíčky  
`swremove PHSS_NNNNN` ... odebere balíček `PHSS_NNNNN`  
`/usr/bin/swremove -x autoreboot=true BUNDLE11` ... odebere bundle `BUNDLE11` a rebootne  
`swverify` ... kontroluje integritu nainstalovaných balíčků  
`update-ux -s /depot` ... update UX  
`/var/adm/sw/swagent.log`, `/var/adm/sw/swremove.log` ... logy  
`uname -r` ... ukáže verzi a release HP-UX  

## Boot/stop proces

`who -r` ... ukáže aktuální runlevel  
`shutdown -hy 0` (`init 0`) ... zastavení systému  
`shutdown -y` (`init S`) ... reboot do Single-user módu (přechod do single-user módu)  
`shutdown -ry 600` ... reboot systému za 10 minut  
`init 0` ... stop systému  
`init 0[s,S,1,2,3,4]` ... zastavení, single, single s konzolí, single + FS mounted, multiuser, network multiuser + grafický, HP VUE. Spustí se, či zastaví služby, které jsou v `/etc/rcX.d`  

Služby:

- `/etc/rcX.d` ... linky do `/sbin/init.d`
- `/sbin/init.d` ... jednotlivé skripty ke službám
- `/etc/rc.config` ... nastavení ke službám. Nastavení přežije restart

`ch_rc -l -p CRON` ... výpis konfigurovatelných parametrů služby cron  
`ch_rc -a -p CRON=0` ... změna parametrů služeb – zakáže spouštění služby cron  
`/sbin/init.d/cron start[stop,start_msg,stop_msg]` ... start, stop, výpis závislostí služby cron  
`/etc/rc.log` ... log soubor spouštění/zastavování služeb  
`ctrl+\` ... přerušení skriptu startování/stopování služeb  

[Boot PA-RISC System](parisc.html#boot)  
[Boot Integrity System](integrity.html#boot)  

- jádro
- init

1. test a namountování FS z `/etc/fstab`  
2. provedení `/etc/inittab`, ten spustí i `/sbin/rc`, který spouští služby, spustí se nastavený runlevel  

### Patchování

`cleanup -c 1 -p` ... ukáže, které informace o starých patchích se smaží  
`cleanup -c 1` ... smaže informace o starých patchích – log je v `/var/adm/cleanup.log`  
`swinstall -i -p -s hp_admn0:/tempo/hpux/depot \*` ... ukáže, jaké patche se aplikují (hit TAB v SAM → Actions → Install)  

Posbírání informací před rebootem:

`ps -ef | sort`  
`vgdisplay -v`  
`crontab -l`  
`bdf`  
`lvlnboot -v`  
`setboot`  
`netstat -rn && netstat -in`  
`ioscan -fn`  
`strings /etc/lvmtab`  
`mount`  
`grep -i ems /var/adm/syslog/syslog.log`  
`swinstall -x patch_match_target=true -x autoreboot=true -s hp_admn0:/tempo/hpux/depot 2>&1 | tee swinstall.log` ... provede patch  
