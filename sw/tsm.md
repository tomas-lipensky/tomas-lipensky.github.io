---
title: Tivoli Storage Manager
---

## TSM client

TSM klient (scheduler) poslouchá na portu 1501

### Start

`/usr/tivoli/tsm/client/ba/bin/dsmc sched -servername= XXXXXXXX`

### Stop

`PID=$(ps -Af|grep "dsmc sched -servername= XXXXXXX"|grep -v grep|awk ' { print $2 } ')`  
`kill -9 $PID`

### Status

`dsmc q session`  
`dsmc q se 91 f=d` ... query session 91 – informace o připojení, ukáže i jaké médium používá  
`q mo dd2185l4 f=d` ... query mount – informace o médiu dd2185l4  

### Logy

`$DSM_DIR/dsmsched.log`  
`$DSM_DIR/dsmerror.log`  

### Nastavení, umístění, logy

`/usr/local/scripts/tsm`  
`/usr/tivoli/tsm/client/ba/bin/`  
`/usr/tivoli/tsm/client/ba/bin/inclexcl.lst`  
`/exploit/logs/tsm/`  
`/exploit/shells/tsm`  
`$DSM_DIR /usr/tivoli/tsm/client/ba/bin/dsm.sys` ... konfigurační soubor pro TSM klient  
`$DSMI_CONFIG /usr/tivoli/tsm/api/bin/dsm.opt`  
`/etc/security/adsm/TSM.PWD` ... heslo

### Instalace

`C:\tsm_images\TSMClient\Program Files 64\Tivoli\TSM\config\dsm.opt` ... vlastní konfigurační soubor, pokud se má použít při instalaci  
`vcredist_x64.exe /install /quiet /norestart /log C:\Windows\Temp\vcredist.inst.log` ... instalace C++ 2010  
`vcredist_x64.exe /install /quiet /norestart /log C:\Windows\Temp\vcredist.inst.log` ... instalace C++ 2012  
`vcredist_x64.exe /q /c:"msiexec /i vcredist.msi /qn` ... alternativa  
`msiexec /i "Z:\tsm_images\TSM_BA_Client\`[`IBM Tivoli Storage Manager Client.msi`](https://www.ibm.com/support/knowledgecenter/en/SSGSG7_7.1.6/client/c_inst_winsilent.md)`" RebootYesNo="No" REBOOT="Suppress" ALLUSERS=1 INSTALLDIR="c:\program files\tivoli\tsm" ADDLOCAL="BackupArchiveGUI,BackupArchiveWeb,Api64Runtime, AdministrativeCmd" TRANSFORMS=1033.mst /qn /l*v "c:\log.txt"`  

### Získání informací o nastavení a zálohách

`dsmc q arch -errorlogname=/tmp/log.log "/source_dir/rep1/*"` ... ukáže zazálohované soubory zadané lokace  
`dsmc q backup -errorlogname=/tmp/log.log` ... ukáže zazálohované soubory  
`dsmc q backup/arch -subdir=yes /FS/*` ... ukáže i podadresáře  
`dsmc q ba "/vpars_archives/hp*/*"` ... seznam zazálohovaných souborů  
`dsmc q ba /vpars_archives -subdir=yes` ... seznam zazálohovaných souborů včetně podadresářů  
`dsmc q ba /vpars_archives -inactive -su=yes` ... seznam souborů i jejich starších verzí (inactive), již přepsáných, su=subdir  
`dsmc q inclexcl -errorlogname=/tmp/log.log` ... získání seznamu include a exclude souborů a adresářů  
`dsmc q file` ... najde soubor (adsmorc ... Oracle backup dělaný aplikací RMAN)  
`dsmc q fi` ... ukáže, které FS (filesets) byly zálohovány  
`dsmc mngt -detail` ... seznam všech management class  
`dsmc query schedule` ... získání nastavení časovače zálohy  
`dsmc q vcl` ... seznam pásek (médií) v knihovně  

### Ovládání – zálohování a obnova

`dsmc archive "/export/eznim/mksysb/ampsv01230prd_sysb"` ... zazálohuje soubor jako archiv (nezapíše jej do backup repository na DSMC serveru)  
`dsmc arch -archsymlink=no '/*'` ... nezálohuje symbolické linky  
`dsmc backup a b c` ... zazálohuje soubory a b c  
`dsmc inc / /usr /var` ... incremental backup – změny oproti minulému backupu. Může se použít retention period ve dnech, či versioning, definovaný v management class, kterou definují TSM admini  
`dsmc retrieve "/export/eznim/mksysb/ampsv01230prd_sysb"` ... obnovení zazálohovaného souboru z archive  
`dsmc restore /aaa` ... obnovení souboru /aaa ze zálohy backup  
`dsmc rest -sub=yes "source_dir/rep1/*" /target_dir/` ... i s podadresáři  
`dsmc rest -pitdate 02/28/06 -pittime 17:03:21 /a` ... obnova souboru podle data (ve Windows `-fromdate -fromtime`, `-todate -totime`)  
`dsmc rest -replace=prompt/no/yes/all /a` ... definice chování při přepisování souborů  
`dsmc rest -inactive -pick /etc/passwd` ... obnoví /etc/passwd, dá na výběr ze všech záloh, i těch starých, přepsáných souborů  
`dsmc rest -errorlogname=/tmp/log.log -sub=yes -inactive -pitdate=10/01/2012 -replace=no "/home/fredhopper/bin/*" bin/` ... obnova souborů z 10. 1. 2012 `"/home/fredhopper/bin/*"` do adresáře bin/, nepřepisuje, včetně podadresářů  
`dsmc rest -virtualnodename=DEAD-SERVER / -su yes` ... obnoví data z jiného stroje – TSM server heslo je potřeba  
`DALSI PREPINACE: -ifnever, -archmc=XXX` ... management class  
`dsmc selective` ... může se použít retention period ve dnech, či versioning, definovaný v management class, kterou definují TSM admini  
`dsmc archive`  
`dsmc arch -archsymlink=no` ... záloha pomocí metody archive, nearchivuje symbolické linky  

### Ostatní

`set password oldpassword newpassword` ... změna hesla  
`set acc backup /home/*/* another.node root` ... umožní restore souborů z tohoto počítače rootovi na počítači another.node  
`dsmc q files -fromnode=ANOTHER.NODE` ... vylistuje zazálohované soubory z jiného počítače  
`dsmc rest -fromnode=ANOTHER.NODE /home/*/* /home/restore/` ... obnoví soubor z jiného počítače  

v `$DSMI_DIR` najdeme nodename užívaný při backupech  
`dsmc -virtualnode=nodedape`  

`Update stg <pool_name> hi=70 lo=30` ... definování thresholdu  
`Migrate stg <pool_name> lo=30 duration=<minutes>` ... přesunutí dat z poolu na pásky, aby threshold byl 30 %  

Storage Agent  
`dsmsta.opt` ... konfigurační soubor vytvořený příkazem (`dsmsta setstorageserver=HOSTNAMEsta mypasswd=tsm4danone myaddress=10.... servername=XXX serverpassword=tsm4danone hladdress=XXX lladdress=XXX`)  
`devconfig` ... konfigurační soubor  

`lsdev -Cc tape`  
musí data odpovídat záznamům v `q pat HOSTNAME.sta f=d` colonne device + online=yes  

START: `nohup /usr/tivoli/tsm/StorageAgent/bin/rc.tsmstgagnt >/dev/console 2>&1 &`  
STOP `kill -9 $PID dsmsta`  

DSMADMC

`Q mount` ... drive usage  
`Q session` ... running sessions  
`Q restore` / cancel restore  
`Q actlog search="keyword"`  
`Q proc` displays tsm processes  
`Cancel proc NUP_PROC` ... může dlouho trvat  

`hostsSTA: q se` display storage agent session (mrknout na lanfree session)  
Free drive v případě robot overload  

`/exploit/scripts/maxdrives NBR_DRIVE`

`cancel proc reclamation`  
`cancel proc migration`

## TSM Server

TSM server poslouchá na portu 1500  

### Nastavení a umístění

`dsmadmc`
