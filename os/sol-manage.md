---
title: Správa systému – uživatele, balíčky, jádro, logy...
---

`admintool` ... manažer nastavení systému  
`boot` ... pořadí bootovacích médií  
`luxadm` ... administrace diskových polí  
luxadm -v display
luxadm -v port
`dmesg` ... zprávy z jádra  
`` /usr/platform/`uname -i`/sbin/prtdiag -v `` ... informace o hardwaru
`modinfo` ... informace o načtených modulech v jádru  
`modload` ... načte modul do jádra  
`modunload` ... odstraní modul z paměti v jádře  
`prtconf` ... ukáže nastavení systému  
`psrinfo` ... informace o procesoru  
`sar` ... (System activity report)  
`showrev` ... ukáže informace o OS  
top  
`vmstat` ... (virtual memory statistics)  
`swap -l` ... ukáže informace o swapu  
`` echo '$c' | adb -k /var/crash/`hostname`/vmunix.0 `` ... analýza system dumpu  
`pstack core.2580` ... analýza dumpu  
[Explorer Data Collector](http://uk.sun.com/service/stb/index.jsp) ... sběrač dat o systému  

## Zařízení

`admintool` ... grafický manažer nastavení systému (uživatele, tiskárny, hosts atd.)  
`iostat -ne` ... statistika chyb v tabulce
`iostat -En` ... upovídaná statistika I/O zařízení  
`prtvtoc /dev/rdsk/c0t1d0s0` ... informace o fyzickém disku – oddíly, velikost atd.  
`drvconfig` ... vytváří zařízení v `/devices`  
`devfsadm` ... udělá všechny příkazy: disks, tapes, atd.  
`devlinks` ... vytvoří /dev/ zařízení pro pseudo zařízení a doplňkové zařízení  
`disks` ... vytvoří /dev/ zařízení pro disky  
`tapes` ... vytvoří /dev/ zařízení pro páskové mechaniky  
`ports` ... vytvoří /dev/ zařízení pro sériové porty  
`rem_drv` ... odinstalování ovladače zařízení  
`sysdef` ... seznam nainstalovaných zařízení  
`/etc/minor_perm` ... práva nově vytvářených zařízení  

## Balíčky, programy, software

`pkgadd` ... přidání balíčku  
`pkgadd -d /patch nmap-4.76-sol9-intel-local` ... nainstaluje balíček /patch/nmap-4.76-sol9-intel-local  
`pkgadd -d . -s spool SMCnmap` ... přesune balíček SMCnmap z aktuálního adresáře do `/var/spool/pkg`  
`pkgchk` ... otestuje nainstalovaný balíček  
`pkgchk -l -P /usr/bin/showrev` ... napíše, zda je nainstalovaný tento soubor, pod jakým balíčkem atd.  
`pkginfo` ... vylistování nainstalovaných balíčků  
`pkginfo -l` ... vylistování podrobných informací o nainstalovaných balíčcích  
`pkgparam` ... informace o balíčcích  
`find /usr/package | pkgproto > Prototype` ... vytváření definice balíčku pro `pkgmk`  
`pkgrm` ... odebere balíček  
`pkgtrans -s Product /var/tmp stream.pkg SUNWzlib SUNWftpr` ... převede balíček, který je adresář, na stream balíček  
`pkgmk` ... vytvoření balíčku. [Postup na tvorbu balíčku](http://www.ibiblio.org/pub/packages/solaris/sparc/html/creating.solaris.packages.html)  
`patchadd 114568-24` ... nainstaluje patch 114568-24  
`patchadd -p` ... ukáže nainstalované patche  
`patchrm 114568-24` ... odinstaluje patch 114568-24  
`showrev -p` ... ukáže nainstalované patche  
`/var/sadm/install/contents` ... všechny nainstalované balíčky, soubory změny  
`/var/sadm/patch` ... seznam patchů  
`/var/sadm/pkg` ... seznam nainstalovaných balíčků  
[sunsolve.sun.com](http://sunsolve.sun.com) ... patche pro Solaris  

## Uživatele

`passwd -x -1 user` ... nastaví maxage na -1 pro uživatele user  
`useradd`  
`userdel`  
`usermod`  
`modprpw -k user` ... vynuluje počítadlo neúspěšných pokusů o přihlášení  
`listusers`, `logins`  
/etc/passwd, /etc/shadow, /etc/group, /etc/pam.conf, /etc/skel/local.profile

## Procesy

`ptree` ... ukáže strom procesů
`pfiles 232` ... ukáže, které soubory má otevřené proces 232
`pgrep tmp` ... ukáže, které číslo procesu má v názvu tmp
`pldd 232` ... ukáže, které knihovny používá proces 232
`prun` ... spustí job
`pstop` ... zastaví job
`pwdx` ... vypíše aktuální cestu, ve které je proces

## Parametry jádra

vi /etc/systemfile
`ndd` ... vytvoří bootovací skript s parametry z předchozího souboru

[[http://uk.sun.com/download/index.jsp?cat=Operating%20Systems&tab=3&subcat=Solaris%20Operating%20Systems|
SUN Software for download]]
