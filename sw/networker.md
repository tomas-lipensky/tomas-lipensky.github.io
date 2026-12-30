
---
title: Networker
---

## Networker klient

Klient je součástí AIXového balíčku `LGTOnw.clnt.rte`

### Nastavení, umístění, logy

`/nsr/apps/logs/nmda_db2.messages.raw` ... logy zálohování  
`/nsr/res/nsrladb` ... konfigurace Networkeru  
`/nsr/logs/daemon.log` ... logy daemonů  
`/bin/nsrexecd` ... Networker agent komunikující se serverem. Daemon, který musí jít  

### Získání informací o nastavení a zálohách

`/usr/bin/mminfo -s SERVER | grep -i KLIENT` ... vylistovat zálohy pro server KLIENT  
`/usr/bin/mminfo -s SERVER -N DB2:/DATABAZE/NODE0000` ... vylistuje všechny zálohy (i na páskách, jež nejsou k dispozici) pro zálohu DB2:/DATABAZE/NODE0000  
`/usr/bin/mminfo -s SERVER -N DB2:/DATABAZE/NODE0000 -q "savetime>=08/01/2014"` ... jako předtím, ale mladší než datum  
`/usr/bin/mminfo -s SERVER -N DB2:/DATABAZE/NODE0000 -q "savetime>=08/01/2014" -ot` ... jako předtím, ale seřadí je podle času  
`/usr/bin/mminfo -s SERVER -N DB2:/DATABAZE/NODE0000 -q "savetime>=08/01/2014" -ot -r volume,name,savetime,ssflags,level,pool` ... jako předtím, ale zobrazí nadefinované sloupce  
`nsrinfo -s frdosinsr1a -n db2 -X All frelixprddb1a` ... listování záloh DB2 i s časem  
  
`/usr/bin/mmlocate -s SERVER | egrep -e "PF5257|PF5256"`		... ukáže umístění pásek  
`PF5257  EXTANN_06/10/2014` ... in library – not available  
`PF5256  EqPhy` ... in tape – available  
  
`/usr/bin/mmpool -s SERVER | grep PF5256` ... ukáže, ke které skupině patří PF5256  
`PF5256     ArchEq1SBrz`  
  
`nsradmin -p nsrexec; print type: NSRLA` ... informace o backup klientovi  

### Záloha DB2

`db2 backup db DATABAZE load /usr/lib/libnsrdb2.so open 1 sessions options @/home/dbuser/nmda_db2.manual.cfg`  
`/usr/bin/nsrdasv -T db2 -s SERVER -g GRUPA -LL -m KLIENT -t 1420630209 -l incr -q -W 78 -N DB2:/DATABAZE/NODE0000 DB2:/DATABAZE/NODE0000`  
`/bin/nsrdasv -z /nsr/apps/config/nmda_db2.cfg -T db2`  

#### Obnova DB2

`db2 restore database QDB taken at TIMESTAMP load /usr/lib/libnsrdb2.so open 1 sessions options @nmda_db2.manual.cfg replace existing` ... obnova DB z Networkeru  
`nsrdb2rlog -s frdosinsr1a -a ELIXLPDP -d /elixdb2/db/loga/ELIXLPDP/OWERFLOW` ... obnova archivovaných logů  

#### Zálohování souborů:

`/usr/bin/save`  
`/usr/bin/save -q -s SERVER -l full -c KLIENT -g GRUPA -L -x /nsr/apps/tmp/db2_system_config_1420671614.txt`  

#### Obnova souboru

[`/usr/bin/recover`](http://www.ipnom.com/Legato-NetWorker-Commands/recover.md) `-s backup_server` ... připojí se k Networker serveru a zapne interaktivní mód pro obnovení – `help` nápověda pro interaktivní mód.  
`/usr/bin/recover -s server -a -d /var/logs` ... zapne neinteraktivní obnovení adresáře (`-d`) /var/logs  
`/usr/bin/recover -s server -t 12/28/2014 -d /tmp /var/adm` ... začne interaktivní mód, úvodní adresář /var/adm k datu 12/28/2014, obnovu provede do /tmp
